# RB8 · Lossless image codec

[Windows x64](https://github.com/Nerwe/rb8-showcase/releases/download/v0.7.0/rb8-windows-x64.zip) · [Linux x64 SDK](https://github.com/Nerwe/rb8-showcase/releases/download/v0.7.0/rb8-linux-x64.zip) · [SHA-256](https://github.com/Nerwe/rb8-showcase/releases/download/v0.7.0/SHA256SUMS.txt) · [Release 0.7.0](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.7.0) · [License](LICENSE)

8-bit and 16-bit grayscale, RGB and alpha · Windows CLI and viewer · C ABI

## Benchmarks · 0.7.0

**71 of 74 files smaller** · **33.78× faster encoding** · **2.01× faster decoding**

RB8 e4 used **6.05% fewer bytes** than JPEG XL e10 across eight application datasets. It won on total size in all eight. JPEG XL e7 encoded faster than RB8 e4.

![RB8 and JPEG XL comparison of size, time and peak memory](charts/performance.svg)

| Profile | Bytes | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|--:|--:|--:|--:|
| RB8 e1 | 5,874,212 | 0.123 | 0.077 | 56.45 | 22.47 |
| RB8 e2 | 3,603,124 | 0.432 | 0.275 | 56.46 | 22.50 |
| RB8 e3 | 2,366,252 | 2.775 | 0.718 | 56.05 | 21.64 |
| RB8 e4 | 2,186,925 | 10.895 | 0.767 | 56.02 | 21.62 |
| JPEG XL e5 | 2,538,533 | 5.853 | 1.693 | 167.25 | 27.54 |
| JPEG XL e7 | 2,468,877 | 7.993 | 1.686 | 168.24 | 27.52 |
| JPEG XL e10 | 2,327,685 | 368.013 | 1.546 | 967.48 | 92.18 |

Windows x64 · 4 workers · lossless C buffer calls · 74 full rasters · 518 exact round trips. The table uses the first pass and stored JPEG XL references. Times are totals. Memory is the highest process working set. File I/O and metadata are excluded.

**Independent panel** · RB8 e4 produced **5.07% fewer bytes** than JPEG XL e10 in total and was smaller on **859/1,000** files. The median per-file size difference was -7.58%. The mix of sources affects both measures. [Full results](BENCHMARKS.md#independent-validation)

[All datasets, repeat runs and methods](BENCHMARKS.md) · [Size by dataset](charts/datasets.svg)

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

**Compatibility** · Upgrade readers to 0.7.0 before enabling the new writer. Older readers lack some RBU3 and Gray8 modes. Use `SIZE_MAX` for buffered C calls. For bounded memory, use `--stream` with non-interlaced PNG. Streaming bypasses Dense and Symbols.

Evaluation binaries only. See [evaluation terms](LICENSE) for permitted use.
