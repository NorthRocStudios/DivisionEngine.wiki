Audio uses an OpenAL backend with a managed streaming mixer, WAV and Ogg Vorbis decoding, 3D attenuation and per-voice FFT analysis. It is driven by ECS components: an `AudioSource` plays a clip, and an `AudioListener` (or the active gameplay camera) defines the ear. A switched-off entity is silent, exactly as it is not rendered.

## Components

### AudioSource

| Field | Default | Meaning |
| --- | --- | --- |
| `clip` | none | `AssetRef<AudioAsset>` to play |
| `playOnAwake` | true | Start automatically when the world starts |
| `volume` | 1 | 0–1 |
| `pitch` | 1 | Playback speed and pitch, 0.1–3 |
| `loop` | false | Restart at the end of the clip |
| `mute` | false | Silence without stopping |
| `spatial` | true | Attenuate and pan in 3D; false is 2D |
| `minDistance` | 1 | Full volume inside this distance |
| `maxDistance` | 50 | Attenuation stops here |
| `rolloff` | `Inverse` | `Linear`, `Inverse`, `Exponent` or `None` |

An `AudioSource` needs a `Transform`; the entity's position is the emitter position and its velocity is derived from frame-to-frame movement. `AudioSystem` applies every field to the live voice each frame, so inspector edits take effect while the sound plays. `mute` is applied as a voice volume of 0, so the clip keeps running and can be unmuted mid-playback.

### AudioListener

| Field | Default | Meaning |
| --- | --- | --- |
| `volume` | 1 | Master volume while this listener is active |

The listener position and orientation come from the listener entity's `Transform`. `volume` is written to `AudioEngine.MasterVolume`; when the listener falls back to a camera without an `AudioListener`, the previous master volume is left untouched.

## Listener selection

`AudioSystem` picks the listener each frame:

1. The first enabled entity with an `AudioListener` component wins.
2. Otherwise it uses the first enabled, active camera that is not the editor camera, preferring a camera with a `Player` component.
3. If neither exists, it logs a warning once and does not update the listener state, so OpenAL keeps the last position and orientation it was given.

This means a camera-only scene still gets sensible 3D audio, and the editor camera never becomes the listener while playing.

## Playback API

`DivisionEngine.Systems.AudioSystem` is the ECS-facing service:

```csharp
AudioSystem audio = W.GetSystem<AudioSystem>()!;

audio.Play(entityId);                       // play now, even if playOnAwake is false
audio.Stop(entityId);
bool playing = audio.IsPlaying(entityId);
AudioVoice? voice = audio.GetVoice(entityId);
AudioSpectrum? spectrum = audio.GetSpectrum(entityId, fftSize: 2048, bands: 32);
```

`AudioSystem` has priority 100, so it runs after gameplay systems have moved transforms. It starts `playOnAwake` sources once, loads clip assets on demand (a source with an unresolved clip is skipped until the load completes), applies per-frame volume/pitch/position changes, releases voices for switched-off entities and deleted entities, and calls `AudioEngine.Update()`. `Play` refuses an entity without `AudioSource`, without `Transform`, or with `Enabled` switched off.

`AudioSystem.Instance` points at the most recently woken world's audio system, which is what editor tooling queries.

For audio outside the ECS, use `DivisionEngine.Audio.AudioEngine` directly:

```csharp
AudioEngine.Initialize();
AudioVoice voice = AudioEngine.Play(clip, volume: 0.8f, loop: true);
AudioVoice positioned = AudioEngine.PlayAt(clip, new float3(4, 1, 0), volume: 1f,
    minDistance: 1f, maxDistance: 30f, rolloff: AudioRolloff.Inverse);
AudioEngine.MasterVolume = 0.7f;
AudioEngine.StopAll();
```

`AudioEngine` exposes `IsInitialized`, `IsAvailable`, `BackendName`, `ActiveVoiceCount`, `MasterVolume`, `Initialize(bool useNullBackend)`, `CreateVoice`, `Play`, `PlayAt`, `PlayGenerator`, `PlayGeneratorAt`, `SetListener`, `Update`, `StopAll` and `Shutdown`. `MasterVolume` is clamped to 0–1 and applied to the backend immediately.

`AudioVoice` exposes `Provider`, `IsPlaying`, `IsFinished`, `Volume`, `Pitch`, `Loop`, `Spatial`, `Position`, `Velocity`, `MinDistance`, `MaxDistance`, `Rolloff`, `Time`, `SampleRate`, `Channels`, `Play`, `Stop`, `Pause`, `Update`, `Finished`, `GetSpectrum` and `Dispose`. `Time` is compensated for frames already queued to the backend, so it reports what the listener hears rather than what the mixer has produced.

## Procedural audio

`IAudioGenerator` supplies float samples on demand through an `AudioSourceProvider`. Clips and generators share the same playback path: `ClipProvider` wraps an `AudioClip`, `GeneratorProvider` wraps a generator.

```csharp
public interface IAudioGenerator
{
    int SampleRate { get; }
    int Channels { get; }
    void Generate(Span<float> destination, int frameCount);
    void Reset();
}
```

The `AudioGenerator` base class supplies a default mono 48 kHz implementation, and `SineGenerator(frequency: 440, amplitude: 0.25, sampleRate: 48000)` is included. `AudioEngine.PlayGenerator` and `PlayGeneratorAt` play one without an asset; generators are treated as infinite streams, so they only stop when the voice is stopped or disposed.

Custom decoders follow the same pattern through `IAudioDecoder` (`Name`, `CanDecode(extension, header)`, `Decode`) and `AudioDecoderRegistry.Register`, which inserts a decoder ahead of the built-ins.

## Spectrum analysis

Per-voice analysis is built in:

- `AudioVoice.GetSpectrum(fftSize, bands)` returns an `AudioSpectrum`; `AudioSystem.GetSpectrum(entityId)` forwards to the entity's voice.
- `AudioSpectrum` exposes `BandCount`, `Bands`, `Magnitudes`, `FftSize`, `SampleRate`, `Rms`, `Peak`, `LoudnessDb`, `DominantFrequency`, `Bass`, `Mid`, `Treble`, `GetRange(startFraction, endFraction)`, and an indexer.
- `AudioAnalyzer.Analyze` works on raw interleaved samples; `AudioAnalyzer.AnalyzeClip` analyzes a clip at a time offset.
- The FFT uses a Hann window by default, 2,048 samples and 32 log-spaced bands. Bands run from 20 Hz to the lower of 20 kHz and Nyquist, and each is normalized to 0–1 from a -80 dB floor.
- `GetRange`, `Bass`, `Mid` and `Treble` take the peak of the bands in their fraction of the spectrum (bass 0–0.25, mid 0.25–0.65, treble 0.65–1), which keeps transients visible rather than averaging them away.
- Each voice keeps a rolling 8,192-frame analysis buffer filled as the backend streams, and the analysis window is delayed by the frames still queued in the backend so it lines up with what is audible.

Spectrum values are plain floats, so they can drive emissive intensity, shader uniforms or scale animation without writing a DSP pipeline.

## Audio assets

WAV and Ogg Vorbis files are decoded into interleaved float clips (`AudioClip`). `AudioAsset.LoadAsync` reads the file bytes and asks `AudioDecoderRegistry` for a decoder, which is chosen by extension and a 64-byte header sniff:

| Decoder | Accepts |
| --- | --- |
| `WavDecoder` | RIFF/WAVE with PCM 8/16/24/32-bit, IEEE float 32/64-bit, and `WAVE_FORMAT_EXTENSIBLE` containers |
| `OggVorbisDecoder` | Ogg Vorbis, decoded through NVorbis |

The built-in decoders are tried in registration order (`WavDecoder`, then `OggVorbisDecoder`); `AudioDecoderRegistry.Register` inserts a custom decoder at the front, so it is tried before both. MP3 files are classified as audio assets but have no decoder in this build, so `AudioAsset.LoadAsync` fails and the asset reports a decode error.

`AudioAsset` exposes the raw bytes as `AudioData`, the decoded `Clip` and `Duration` (0 until the clip loads). `AudioClip` carries `Name`, `SampleRate`, `Channels`, `Samples`, `FrameCount`, `Duration` and the `LoopStartFrame`/`LoopEndFrame` loop points, plus `Silence`, `Sine` and `Peak` helpers. Looping respects the loop points; a zero-length range loops the whole clip.

## Diagnostics and lifecycle

- The backend falls back to a silent `NullAudioBackend` if OpenAL cannot initialize, so the editor still runs without an audio device. Null voices still advance their position and finish on time, so code that waits for a sound to end behaves the same.
- OpenAL voices stream 16-bit mono or stereo buffers. Clips with more than two channels are downmixed into stereo pairs before upload.
- `AudioEngine.Update` disposes voices as they finish, because the engine owns the native OpenAL sources and buffers it creates.
- Voices are disposed when their clip ends, when their entity is destroyed or switched off, on `Unload`, and on `AppExit`.
- A switched-off entity (`Enabled.isEnabled = false`) is silent: `AudioSystem` stops its voice and clears its play-on-awake latch, so switching it back on starts the sound again. `--cli enabledtest` verifies the stop/resume behavior.
- Changing `AudioListener.volume` updates the master gain; `AudioSource.volume` is per voice.

## Example: a 3D ambience emitter

1. Add an entity (**Add → Empty Entity**) and give it an **Audio Source** component from the Properties window's Add Component flyout.
2. Assign a `.wav` or `.ogg` asset to `clip`.
3. Leave `spatial` enabled and set `minDistance`/`maxDistance` to the audible range.
4. Add an **Audio Listener** component to an entity, or rely on the active gameplay camera.
5. Press Play. `AudioSystem` starts the source, attenuates it by distance and pans it relative to the listener.

For reactive visuals, query `GetSpectrum(entityId)` each frame and feed `Bass`, `Mid`, `Treble` or individual bands into your own components.
