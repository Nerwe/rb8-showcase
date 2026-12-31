# RB8 · Lossless image codec

[Windows x64](https://github.com/Nerwe/rb8-showcase/releases/download/v0.7.1/rb8-windows-x64.zip) · [Linux x64 SDK](https://github.com/Nerwe/rb8-showcase/releases/download/v0.7.1/rb8-linux-x64.zip) · [SHA-256](https://github.com/Nerwe/rb8-showcase/releases/download/v0.7.1/SHA256SUMS.txt) · [Release 0.7.1](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.7.1) · [License](LICENSE)

8-bit and 16-bit grayscale, RGB and alpha · Windows CLI and viewer · C ABI

## Benchmarks · 0.7.1

RB8 e4 used **7.70% fewer bytes** than JPEG XL e10 on 74 application images. It produced smaller files on **74/74** and won all five metrics on **65/74** by median count across three passes.

![Comparison of size, time and peak memory](charts/performance.svg)

| Profile | Bytes | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|--:|--:|--:|--:|
| RB8 e1 | 5,874,212 | 0.123 | 0.079 | 56.00 | 22.12 |
| RB8 e2 | 3,603,124 | 0.400 | 0.241 | 56.03 | 22.51 |
| RB8 e3 | 2,257,941 | 1.619 | 0.652 | 54.34 | 21.71 |
| RB8 e4 | 2,148,497 | 2.864 | 0.631 | 54.34 | 21.26 |
| JPEG XL e5 | 2,538,533 | 5.853 | 1.693 | 167.25 | 27.54 |
| JPEG XL e7 | 2,468,877 | 7.993 | 1.686 | 168.24 | 27.52 |
| JPEG XL e10 | 2,327,685 | 368.013 | 1.546 | 967.48 | 92.18 |

Windows x64 · 4 workers · in-memory lossless C calls. RB8 e4 uses the median of three panel totals per metric. Other RB8 levels use one pass. JPEG XL uses stored results on identical pixels. Peaks include caller buffers. File I/O and metadata are excluded.

On the 1,000-image development panel, e4 saved **5.57%** in total and was smaller than JPEG XL e10 on **864/1,000** files. This panel was used for tuning.

[Datasets and repeat runs](BENCHMARKS.md) · [Size by dataset](charts/datasets.svg)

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
| e3 | Whole-symbol coding, label maps, documents and eligible Gray16 filters |
| e4 | Dense search on all eight layouts |

**Input** · Static PNG, JPEG, WebP, BMP, PNM and QOI. Decode writes PNG. Pixel samples, including hidden RGB, are preserved. Supported EXIF, ICC and XMP can travel with the image. JPEG inputs may grow. Original container bytes are not preserved.

**Compatibility** · Upgrade readers to 0.7.1 before enabling the new writer. Older readers may reject new RGB8, indexed color, document and 16-bit streams. Use `SIZE_MAX` for buffered C calls. For bounded memory, use `--stream` with non-interlaced PNG. Streaming bypasses Dense and Symbols.

Evaluation binaries only. See [evaluation terms](LICENSE) for permitted use.
