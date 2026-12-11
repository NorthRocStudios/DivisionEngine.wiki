Division Engine is free and open-source software licensed under the **MIT License**.

## You may

- Use it for any purpose, commercial or non-commercial.
- Modify it, including for a closed-source product.
- Distribute copies, including inside a closed-source game or tool.
- Sell software built with it.

## You must

- Include the original copyright notice and the permission notice in copies of the
  engine or substantial portions of it.
- Keep the MIT notice intact in files you redistribute.

There is no requirement to publish your game's source, and no copyleft obligation on
your own code. The engine can be used in a proprietary product.

## One exception: terrain erosion filter

`DivisionEngine.Core/Rendering/Terrain/TerrainRendering.cs` contains code derived from
Rune Skovbo Johansen's **Advanced Terrain Erosion Filter** (Phacelle noise and the
erosion filter). Those portions remain under the **Mozilla Public License 2.0** and are
not relicensed by the project. The rest of that file, and the rest of Division Engine,
is MIT. Attribution and the exact files are listed in `THIRD_PARTY_NOTICES.md` in the
source repository.

If you modify the MPL-2.0 portions, the MPL requires you to make those specific files
available under MPL-2.0 when you distribute them. The rest of your project is
unaffected.

## Third-party components

Division Engine ships with third-party libraries, each under its own license:
Avalonia UI, Silk.NET, SkiaSharp, CommunityToolkit.Mvvm, ReactiveUI, Material.Icons,
Roslyn, NVorbis, System.Management, the Inter typeface and DivisionCompute/DivisionMath.
See `THIRD_PARTY_NOTICES.md` for the versions and licenses.

## Names

The MIT license does not grant trademark rights. If you fork the engine, do not use the
NorthRoc Studios or Division Engine names to promote your fork.

Full terms: [LICENSE](https://github.com/NorthRocStudios/DivisionEngine/blob/master/LICENSE)
and [THIRD_PARTY_NOTICES.md](https://github.com/NorthRocStudios/DivisionEngine/blob/master/THIRD_PARTY_NOTICES.md).
