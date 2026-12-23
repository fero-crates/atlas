# atlas-pack

Command-line offline sprite-sheet and 2D texture atlas packer bundled with [`atlas`](index.html).

## Usage

Pack a directory of sprites (`PNG`, `JPEG`, `WebP`, `QOI`, `BMP`, `TGA`, `PPM`) into compact power-of-two atlas pages and a JSON [`AtlasManifest`](struct.AtlasManifest.html):

```sh
atlas-pack assets/sprites -o build/atlases -n sprites --trim --rotate --extrude 1
```

## Options

| Flag | Default | Description |
|---|---|---|
| `-o, --output <DIR>` | `.` | Output directory for generated atlas images and manifest JSON |
| `-n, --name <NAME>` | `atlas` | Base filename (`sprites.png` / `sprites_0.png` + `sprites.json`) |
| `-f, --format <FMT>` | `png` | Output image format: `png`, `webp`, `qoi`, `bmp`, `tga` |
| `--max-width <PX>` / `--max-height <PX>` | `4096` | Maximum atlas page dimensions |
| `--min-width <PX>` / `--min-height <PX>` | `64` | Minimum atlas page dimensions |
| `-p, --padding <PX>` | `1` | Empty gutter between adjacent sprites and outer borders |
| `-e, --extrude <PX>` | `0` | Extrude edge pixels outward on all sides to prevent sampling/mipmap bleed |
| `-a, --alignment <PX>` | `1` | Coordinate and slot alignment (e.g. `4` for BCn/ASTC compressed blocks) |
| `--rotate` | `false` | Allow 90-degree clockwise rotation for tighter packing |
| `--trim` | `false` | Trim fully transparent margins while preserving `source_width`/`source_height` and `trim_x`/`trim_y` |
| `--no-pot` | `false` | Disable power-of-two page sizing (pack tightly to content bounds) |
| `--square` | `false` | Force square pages (`width == height`) |
| `--max-pages <N>` | unlimited | Cap the number of output pages |
| `--compact` | `false` | Emit compact JSON instead of pretty-printed JSON |
| `-q, --quiet` | `false` | Suppress summary output on stdout |

## Loading the Manifest at Runtime

Enable the `serde` feature on `atlas` and deserialize directly into [`AtlasManifest`](struct.AtlasManifest.html):

```fero
use atlas::AtlasManifest;

let raw = std::fs::read_to_string("build/atlases/sprites.json").unwrap();
let manifest: AtlasManifest = json::from_str(&raw).unwrap();
let hero = manifest.get("hero/idle_0").unwrap();
```
