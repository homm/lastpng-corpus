# LastPNG benchmark corpus

4,079 distinct static PNG files, totaling exactly 1,000,000,000 bytes. The total covers the original image files only. Each file retains the bytes, dimensions, color representation, ancillary chunks and original compression supplied by its source.

## Composition

The two resolutions in each row identify the smallest and largest images by pixel count. MB uses decimal units.

| Directory | Content | Target MB | Actual MB | Files | Smallest image | Largest image |
|---|---|---:|---:|---:|---:|---:|
| screens | Screenshots and UI documentation | 170 | 175.303 | 1,231 | 33 × 33 | 1,313 × 20,667 |
| maps | Maps, plots and diagrams | 150 | 149.921 | 260 | 256 × 256 | 6,000 × 4,800 |
| sprites | Icons, sprites and atlases | 60 | 59.933 | 470 | 12 × 12 | 6,144 × 6,144 |
| documents | Newspapers, book pages and OCR material | 150 | 149.983 | 1,273 | 38 × 21 | 5,988 × 7,046 |
| photos | Photographs | 220 | 219.359 | 67 | 576 × 576 | 6,000 × 4,000 |
| art | Paintings, illustrations and rendered scenes | 140 | 140.095 | 89 | 255 × 304 | 6,000 × 4,955 |
| science | Microscopy, masks and material maps | 105 | 104.999 | 494 | 256 × 256 | 4,096 × 4,096 |
| format | PNG format and geometry fixtures | 5 | 0.408 | 195 | 1 × 1 | 1,266 × 610 |

Format fixtures are small by design. Most of the unused format budget went to screen content. The screen group includes cropped dialogs, plots and map previews from application manuals as well as full pages and game screenshots. OCR line crops, normalized pages and page-segmentation overlays share the documents group.

## Storage modes and image structure

Counts come from the physical IHDR fields. Depth is bits per sample, or bits per palette index. A dash marks a combination PNG does not support.

| Color type | 1 bit | 2 bits | 4 bits | 8 bits | 16 bits |
|---|---:|---:|---:|---:|---:|
| Gray (0) | 16 | 3 | 17 | 1013 | 16 |
| RGB (2) | — | — | — | 823 | 15 |
| Indexed (3) | 12 | 18 | 39 | 177 | — |
| Gray + alpha (4) | — | — | — | 9 | 8 |
| RGBA (6) | — | — | — | 1909 | 4 |

Adam7 appears in 36 files and tRNS in 110. All five row filters occur. The corpus includes one-pixel-wide gradients and packed rows with odd widths.

| Group | Under 0.1 MP | 0.1–<1 MP | 1–<4 MP | 4–<16 MP | 16 MP and up |
|---|---:|---:|---:|---:|---:|
| screens | 125 | 892 | 188 | 25 | 1 |
| maps | 2 | 246 | 11 | 0 | 1 |
| sprites | 440 | 8 | 18 | 3 | 1 |
| documents | 320 | 21 | 709 | 220 | 3 |
| photos | 0 | 21 | 43 | 2 | 1 |
| art | 3 | 71 | 12 | 2 | 1 |
| science | 368 | 112 | 8 | 5 | 1 |
| format | 192 | 3 | 0 | 0 | 0 |

### Cross-sections

The table counts RGB8 files at both ends of local horizontal repetition. Sampling uses adjacent pixel pairs at native resolution, in nine windows of up to 96 × 96 pixels centered approximately across the image. Pairs crossing row boundaries are excluded. The comparison uses decoded 8-bit RGBA values. Repetition measures one property of the pixels and does not predict compression ratio on its own.

| Group | RGB8 files | At least 80% equal pairs | At most 25% equal pairs |
|---|---:|---:|---:|
| screens | 378 | 273 | 14 |
| maps | 46 | 28 | 5 |
| sprites | 4 | 0 | 1 |
| documents | 285 | 284 | 0 |
| photos | 66 | 3 | 51 |
| art | 12 | 0 | 10 |
| science | 1 | 0 | 1 |
| format | 31 | 9 | 13 |

The four Leptonica Dreyfus images show the same printed content as 1-bit grayscale and 2-, 4- and 8-bit indexed PNGs. Other crossings include 16-bit rendered film frames, a 4096 × 4096 16-bit displacement map, and fully opaque images stored with an alpha channel. Related variants, OCR pages and crops, and render baselines can depict the same content. Byte-level uniqueness does not imply independent scenes.

## Sources and licenses

Each line in [main.jsonl](main.jsonl) gives the original filename, download URL, upstream credit, license statement, byte length and SHA-256. GitHub URLs pin the repository revision. For BBBC038v1, use the ZIP URL and the exact archive_member path. Upstream notices and credit lists are in [notices](notices/).

[subset.jsonl](subset.jsonl) contains 408 full records from `main.jsonl` covering 93,327,013 source bytes. The original sample was stratified by eight content categories and source PNG size bins. To represent large, hard-to-compress images, record 110 now uses `art/b5fa0a3823c7-00002517.png` in place of `art/6f6feb385cd6-big_buck_bunny_07891.png`. All other records retain their order. Both manifests refer to the same PNG paths. PGO uses this subset at all six compression levels. When evaluating older PGO builds, account for the previous training membership.

| Material | Source |
|---|---|
| Photos, screen content and PngSuite | [CLIC 2025, GB82, GB82-SC, QOI web screenshots and PngSuite mirror](https://github.com/imazen/codec-corpus). CLIC uses the Unsplash License. Its upstream training and final-test paths are retained in the manifest. |
| Application UI, geographic rendering and plots | [QGIS documentation](https://github.com/qgis/QGIS-Documentation), [QGIS renderer baselines](https://github.com/qgis/QGIS), [Matplotlib](https://github.com/matplotlib/matplotlib), [Audacity Manual](https://manual.audacityteam.org/), [Godot documentation](https://github.com/godotengine/godot-docs) |
| Game art and frames | [The Battle for Wesnoth](https://github.com/wesnoth/wesnoth), [Flare](https://github.com/flareteam/flare-game), [Big Buck Bunny and Sintel PNG frames hosted by Xiph.Org](https://media.xiph.org/) |
| Books, text and conformance tests | [Old Books Dataset](https://github.com/PedroBarcha/old-books-dataset), [Leptonica](https://github.com/DanBloomberg/leptonica), [Tesseract test data](https://github.com/tesseract-ocr/test), [Go PNG test data](https://github.com/golang/go/tree/go1.26.1/src/image/png/testdata) |
| Scientific and measurement imagery | [BBBC038v1, Broad Bioimage Benchmark Collection, Caicedo et al. (2019)](https://bbbc.broadinstitute.org/BBBC038), [Poly Haven](https://polyhaven.com/textures) |
| Large landscape, historical newspapers, painting and shaded-relief map | Individual Wikimedia Commons file description pages are linked per image in the manifest. |

## Validation and manifest fields

Each accepted file passed a PNG chunk CRC check, IDAT zlib checksum and stream-end check, scanline length check for every pass, and a full Pillow decode. Every installed file was then read back and checked against its recorded size and SHA-256.

- filters counts scanlines using None, Sub, Up, Average and Paeth, in that order. Each Adam7 pass contributes its own rows. idat_bytes is the total compressed payload across IDAT chunks.
- sample_neighbor_equal ranges from 0 to 1. sample_colors_rgba8 counts distinct decoded colors over the same windows. Both use 8-bit comparison values, including for 16-bit sources.
- alpha_rgba8 describes the decoded 8-bit alpha plane over the whole image: opaque, binary (contains transparent pixels and no intermediate alpha), or partial (contains intermediate alpha). color_type and trns describe the stored representation.
- palette_entries records the PLTE count where present. blob is the Git-style SHA-1 object ID where supplied. sha256 always hashes the original file bytes.

To verify the current copy, run this from the corpus directory with Python 3.

```python
from pathlib import Path
import hashlib, json
rows = [json.loads(line) for line in Path("main.jsonl").read_text().splitlines()]
assert {Path(r["path"]) for r in rows} == set(Path(".").rglob("*.png"))
assert len({r["sha256"] for r in rows}) == len(rows)
assert sum(r["size"] for r in rows) == 1_000_000_000
for r in rows:
    data = Path(r["path"]).read_bytes()
    assert len(data) == r["size"] and hashlib.sha256(data).hexdigest() == r["sha256"], r["path"]
```
