# RB8 · Lossless image codec

[Windows x64](https://github.com/Nerwe/rb8-showcase/releases/download/v0.6.1/rb8-windows-x64.zip) · [Linux x64 SDK](https://github.com/Nerwe/rb8-showcase/releases/download/v0.6.1/rb8-linux-x64.zip) · [SHA-256](https://github.com/Nerwe/rb8-showcase/releases/download/v0.6.1/SHA256SUMS.txt) · [Release 0.6.1](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.6.1) · [License](LICENSE)

8-bit and 16-bit grayscale, RGB and alpha · Windows CLI and viewer · C ABI

## Benchmarks

**67 of 74 files smaller** · **6.83× faster encoding** · **3.62× slower decoding**

RB8 e4 vs JPEG XL e10 on eight application datasets. Total size fell **3.46%**.

![RB8 and JPEG XL comparison of size, time and peak memory](charts/performance.svg)

| Profile | Bytes | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|--:|--:|--:|--:|
| RB8 e1 | 5,874,212 | 0.116 | 0.075 | 56.39 | 22.43 |
| RB8 e2 | 3,603,124 | 0.394 | 0.249 | 56.42 | 22.48 |
| RB8 e3 | 3,138,944 | 12.221 | 0.601 | 71.37 | 22.45 |
| RB8 e4 | 2,247,126 | 53.885 | 5.589 | 122.55 | 88.38 |
| JPEG XL e5 | 2,538,533 | 5.853 | 1.693 | 167.25 | 27.54 |
| JPEG XL e7 | 2,468,877 | 7.993 | 1.686 | 168.24 | 27.52 |
| JPEG XL e10 | 2,327,685 | 368.013 | 1.546 | 967.48 | 92.18 |

Windows x64 · 4 workers · lossless C buffer calls · 74 full rasters · 518 exact round trips. Times are totals. Memory is the highest process working set. File I/O and metadata are excluded.

[All datasets and methods](BENCHMARKS.md) · [Size by dataset](charts/datasets.svg)

## Quick start

Extract the Windows package and run in PowerShell.

```powershell
.\rb8.exe encode input.png image.rb8 -e 3
.\rb8.exe decode image.rb8 output.png
.\rb8.exe view image.rb8
```

## Compression modes

| Effort | Use |
|:--|:--|
| e1 · default | Fast capture |
| e2 | Spatial prediction, palettes and labels |
| e3 | Whole-symbol coding on 8-bit inputs |
| e4 | Dense search on all eight layouts |

**Input** · Static PNG, JPEG, WebP, BMP, PNM and QOI. Decode writes PNG. Pixel samples, including hidden RGB, are preserved. Supported EXIF, ICC and XMP can travel with the image. JPEG inputs may grow. Original container bytes are not preserved.

**Compatibility** · Use a 0.6.x reader for RBU3. Use `SIZE_MAX` for buffered C calls. For bounded memory, use `--stream` with non-interlaced PNG. Streaming bypasses Dense and Symbols.

Evaluation binaries only. See [evaluation terms](LICENSE) for permitted use.
