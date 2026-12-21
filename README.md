# RB8 lossless image codec

RB8 compresses static raster images and restores every decoded pixel sample. The photographic mode is tuned for RGB8. The streaming mode handles 8- and 16-bit grayscale, RGB and alpha rasters with bounded codec workspace. Archives can also carry supported EXIF, ICC and XMP metadata.

## [RB8 0.5.0 evaluation binaries](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.5.0)

| Platform | Download | Contents |
|---|---|---|
| Windows x64 | [Windows binary package](https://github.com/Nerwe/rb8-showcase/releases/download/v0.5.0/rb8-windows-x64.zip) | CLI, viewer, DLL and import library |
| Linux x64 | [Linux binary package](https://github.com/Nerwe/rb8-showcase/releases/download/v0.5.0/rb8-linux-x64.zip) | Shared library |

The binaries come from RB8 revision `c7fd2f4`. Each ZIP contains the binaries, the C header, a quick start and a single LICENSE file with the [evaluation terms](LICENSE) and third-party notices. [SHA-256 checksums](https://github.com/Nerwe/rb8-showcase/releases/download/v0.5.0/SHA256SUMS.txt)

After extracting the Windows package, run the following from PowerShell in the extraction directory.

```powershell
.\rb8.exe encode input.png image.rb8 -e 3
.\rb8.exe decode image.rb8 output.png
.\rb8.exe view image.rb8
```

## Supported inputs

The Windows CLI accepts these static raster formats. File extensions are listed for convenience. The CLI detects the format from the file contents.

| Input format | Common extensions |
|---|---|
| PNG | `.png` |
| JPEG | `.jpg`, `.jpeg` |
| WebP | `.webp` |
| BMP | `.bmp` |
| Netpbm | `.pnm`, `.pbm`, `.pgm`, `.ppm`, `.pam` |
| QOI | `.qoi` |

Animated PNG and WebP are rejected. GIF, TIFF, HEIC, AVIF, SVG and camera RAW formats require conversion before import. The `decode` command produces PNG from an `.rb8` archive. RB8 preserves decoded pixel samples and supported metadata. Recovery of original JPEG file bytes is outside that scope.

### Bit depth and transparency

- **RGB8 photographs.** Use `-e 3` for photographic inputs. Add `--trace` to see which encoder was selected.
- **Gray8.** Use `-e 4` for eligible photographs and textures. Efforts 2–4 can also compact label maps and binary scans.
- **RGBA8 and 16-bit images.** Use `-e 4` to enable the highest compression setting for these inputs. RB8 preserves all samples, including RGB under fully transparent pixels. Interlaced PNG and other supported formats may use an in-memory import path with a pixel limit.
- **Large rasters.** Use `--stream` for bounded-memory encoding of a non-interlaced PNG. The raw streaming commands also accept tightly packed interleaved samples.

### What's new in 0.5.0

- Gray8 tone prediction uses recent prediction errors and can pack sparse intensity levels into consecutive ranks. The model applies to eligible images from 4,096 to 655,360 pixels. Larger images use the block path.
- Updated RGB8 predictor selection and decoding, compact RGBA8 icons and fitted Gray16 prediction.
- The new C function `rb8_encode_effort` accepts a numeric effort from 1 to 4. Link the matching library and include `rb8.h`. The ABI version remains 1.

**Breaking changes.** Keep your originals and the matching old decoder. RB8 0.5.0 rejects RGB8 IDs 2, 4 and 6–9, prototype W16 and experimental v22 modes 0 and 1. Update readers before writing Gray8 v20/v22, RGBA8 v21 or fitted Gray16 v14. Use numeric efforts instead of the retired named RGB8 options.

## Benchmarks

### Gray8 photographs and textures

On 36 held-out files, RB8 e4 used **22,744 fewer bytes** than JPEG XL e10. The saving came from textures. JPEG XL e10 had the smaller photo total.

| Dataset | Files | RB8 e4 bytes | JPEG XL e10 bytes | RB8 change | Smaller files |
|---|---:|---:|---:|---:|---:|
| BOSSBase photographs | 24 | 2,683,108 | 2,679,855 | +0.12% | 12 |
| Kylberg textures | 12 | 1,847,696 | 1,873,693 | -1.39% | 11 |
| **Total** | **36** | **4,530,804** | **4,553,548** | **-0.50%** | **23** |

With four workers per codec on Windows, RB8 e4 took 98.83 ms to encode and 139.13 ms to decode the set. JPEG XL e5 took 2,186.41 ms and 469.63 ms. These are in-memory measurements of the development build used for the 0.5.0 comparison. The samples come from two known collections and cover Gray8 only. [Test conditions, memory and limitations](BENCHMARKS.md#gray8-photographs-and-textures) · [Per-image measurements](gray8-results.csv)

### Earlier RGB8 results from 0.4.0

The five-image comparison covers two photographs, a game screenshot and two textures. All decoded pixel bytes matched the inputs. Times are totals in seconds. Memory is the peak process working set. RB8 used a four-worker limit and JPEG XL used three pool workers plus the calling thread.

| Setting | Bytes | Encode (s) | Decode (s) | Encode peak (MiB) | Decode peak (MiB) |
|---|---:|---:|---:|---:|---:|
| RB8 e3 | 3,576,190 | 0.7809 | 0.5505 | 22.08 | 9.62 |
| JPEG XL e7 | 3,851,625 | 2.8454 | 0.4744 | 68.17 | 16.65 |
| JPEG XL e8 | 3,833,134 | 5.6606 | 0.4340 | 67.77 | 16.73 |
| JPEG XL e9 | 3,834,065 | 12.6503 | 0.4699 | 70.06 | 16.62 |
| JPEG XL e10 | 3,739,709 | 146.3139 | 0.5667 | 205.07 | 16.88 |

RB8 e3 used 4.37% fewer bytes than JPEG XL e10 in total and produced smaller files on four of the five inputs. JPEG XL e7 through e9 decoded faster at these settings. One run per input makes small timing differences uncertain. [All effort levels, worker settings and the separate 32-image panel](BENCHMARKS.md#rgb8-effort-comparison)

### RGBA8 during development

The earlier RGBA8 tests verified exact recovery, including RGB under transparent pixels. The texture and PNGImg subsets are part of the 630-image comparison. The full PNGImg row adds 34 images from the same collection. Against the previous development build, 449 of the 664 archives shrank and 215 kept the same size. Archives with sparse frequency tables, regional prediction or sphere prediction require a current decoder.

| RGBA8 dataset | Images | RB8 e4 bytes | JPEG XL e7 bytes | RB8 size change vs e7 | RB8 wins |
|---|---:|---:|---:|---:|---:|
| Timed sample | 130 | 63,581,393 | 64,310,544 | -1.13% | 30 |
| Additional sample | 500 | 171,158,869 | 165,933,354 | +3.15% | 94 |
| Combined | 630 | 234,740,262 | 230,243,898 | +1.95% | 124 |
| PNGImg subset | 126 | 111,068,830 | 108,167,308 | +2.68% | 18 |
| Remaining eligible PNGImg | 34 | 25,441,543 | 24,754,949 | +2.77% | 3 |
| All eligible PNGImg | 160 | 136,510,373 | 132,922,257 | +2.70% | 21 |
| Textures | 278 | 74,204,384 | 73,356,961 | +1.16% | 47 |
| Normal maps within textures | 53 | 8,192,394 | 8,536,950 | -4.04% | 11 |

Excluding the largest cutout from the timed sample leaves 129 files. The RB8 total differs from JPEG XL e7 by -8,151 bytes (-0.018%). The 630-image comparison includes more textures, screenshots and icons.

### CLI performance on the 130 timed images

| Codec | Encode (s) | Restore PNG (s) | Peak encode (MiB) | Peak restore (MiB) |
|---|---:|---:|---:|---:|
| RB8 e4 | 14.78 | 6.33 | 109.26 | 126.89 |
| JPEG XL e7 | 73.75 | 24.00 | 332.41 | 156.66 |

Windows x64, AMD Ryzen 7 250, four workers requested per codec. One alternating round includes process startup and file I/O. Restored RGBA samples matched byte for byte. Peak memory is the largest process working set.

On all 160 PNGImg images, the sum of median in-memory decode times changed from 4.1826 to 4.2697 seconds (+2.08%) across four alternating rounds per build. The report includes JPEG XL e10 sizes for 72 matching images. It also covers Gray16, RGB16, RGBA16 and earlier RGB8 photo benchmarks.

[Full comparison](BENCHMARKS.md#rgba8-development-results) · [PNGImg results](BENCHMARKS.md#pngimg-predictor-results) · [Texture results](BENCHMARKS.md#texture-results-across-both-rgba8-panels)
