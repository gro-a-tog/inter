# Inter

This repository holds the font files of [Inter](https://rsms.me/inter/) as a
Zig package, for a program that ships the typeface with itself. Inter is by
Rasmus Andersson and the Inter Project Authors, under the SIL Open Font
License 1.1. The license is in `LICENSE.txt`.

Upstream's repository holds the sources of the typeface. Upstream publishes
the font files in its release archives, so this repository is not a copy of
upstream's history. It holds three files of one release, unchanged:

| File | What it is |
|---|---|
| `InterVariable.ttf` | The upright faces, as one variable font. |
| `InterVariable-Italic.ttf` | The italic faces, as one variable font. |
| `LICENSE.txt` | The license, which every copy of the fonts has to include. |

Both fonts have the family name "Inter Variable". Each has two axes: weight
(`wght`, 100 to 900, default 400) and optical size (`opsz`, 14 to 32,
default 14). Neither is hinted.

## Where the files come from

The files come from release 4.1 of 2024-11-16, which upstream built from tag
`v4.1`, commit `e3a3d4c57d5ecc01453a575621882a384c1995a3`:

```text
https://github.com/rsms/inter/releases/download/v4.1/Inter-4.1.zip
```

| File | SHA-256 |
|---|---|
| `Inter-4.1.zip` | `9883fdd4a49d4fb66bd8177ba6625ef9a64aa45899767dde3d36aa425756b11e` |
| `InterVariable.ttf` | `4989b125924991b90d05b2d16e0e388c48f7d5bb8b30539bbf9c755278d0ccaf` |
| `InterVariable-Italic.ttf` | `d6f1f6a172d9e588438db9f986fd5cfad7b30f644374080a8a9d4d91e344586f` |
| `LICENSE.txt` | `262481e844521b326f5ecd053e59b98c8b2da78c8ee1bdbb6e8174305e54935a` |

To check a clone, run this in it and compare the output with the checksums
above:

```sh
sha256sum InterVariable.ttf InterVariable-Italic.ttf LICENSE.txt
```

## Using it in a build

Add the package to `build.zig.zon`, pinned by commit:

```sh
zig fetch --save git+https://github.com/gro-a-tog/inter#<commit>
```

The package has no build script. A `build.zig` refers to its files by path:

```zig
const inter = b.dependency("inter", .{});
const fonts = [_][]const u8{ "InterVariable.ttf", "InterVariable-Italic.ttf", "LICENSE.txt" };
for (fonts) |name| {
    const install = b.addInstallFile(inter.path(name), b.fmt("share/fonts/inter/{s}", .{name}));
    b.getInstallStep().dependOn(&install.step);
}
```

Install `LICENSE.txt` wherever the fonts go.

A program that draws text with Pango registers each font file before it lays
out any text, with `pango_font_map_add_font_file` (Pango 1.56 and later), and
then asks for the family "Inter Variable".

## Taking a new release

1. Download the release archive from upstream's release page and unpack it.
2. Replace the three files with the ones in the archive.
3. Update the release, the commit and the checksums above, and the version
   in `build.zig.zon`.
4. Commit. Programs pin this repository by commit, so never rewrite its
   history.
