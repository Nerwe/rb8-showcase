# RB8 0.7.1 · Application benchmarks

RB8 e4 used **7.70% fewer bytes** than JPEG XL e10 on 74 application images. It produced smaller files on **74/74** and won all five metrics on **65/74** by median count across three passes.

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

Fresh process per operation. The measurements use a local optimized Windows build before packaging on GitHub Actions. JPEG XL 0.13.0 preserves hidden RGB. All decoded samples were checked. The peak is the largest process working set on the panel. Small timing and memory differences are inconclusive.

Measured Windows DLL SHA-256 `ecb708bbad236e4c7766080e79bc90eb6ee7d9980b20367362db2f3c8e7f7c79`

## Release checks

| Pass | Bytes | Encode s | Decode s | Enc MiB | Dec MiB | Smaller | All five |
|:--|--:|--:|--:|--:|--:|--:|--:|
| 1 | 2,148,497 | 2.864 | 0.634 | 54.34 | 21.26 | 74 | 66 |
| 2 | 2,148,497 | 2.827 | 0.608 | 54.34 | 21.71 | 74 | 65 |
| 3 | 2,148,497 | 3.020 | 0.631 | 54.75 | 21.26 | 74 | 65 |

Each pass paired the candidate with 0.7.0, alternating which build ran first. All five means strictly smaller size, shorter encode and decode times and lower peak memory for both operations on one image versus JPEG XL e10. All 74 archive hashes matched across passes.

The six bilevel pages account for 232.83 s of the JPEG XL e10 encode time. Excluding those pages gives these totals for 68 images.

| Profile | Bytes | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|--:|--:|--:|--:|
| RB8 e4 | 1,994,277 | 2.783 | 0.546 | 14.16 | 10.52 |
| JPEG XL e10 | 2,147,009 | 135.180 | 0.931 | 74.34 | 21.05 |

The C ABI tests passed on Windows and Linux x64. In 46 cross-platform cases spanning all eight layouts, both libraries produced identical archives and decoded each other’s output exactly. CLI and C output matched in 50 PNG checks. These tests do not guarantee identical archives for every build.

## Size relative to JPEG XL e10

Negative values mean smaller files. The last two columns use e5 and e7 as the reference for RB8 e4.

| Set | N | e1 | e2 | e3 | e4 | e4 smaller | All five | e4 vs e5 | e4 vs e7 |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| All | 74 | +152.36% | +54.79% | -3.00% | -7.70% | 74/74 | 65/74 | -15.36% | -12.98% |
| Steel | 18 | +70.51% | +70.51% | -2.71% | -4.53% | 18/18 | 16/18 | -2.75% | -2.78% |
| DICOM | 7 | +88.53% | +88.53% | -3.43% | -5.92% | 7/7 | 6/7 | -11.75% | -11.28% |
| Ultrasound | 1 | +114.47% | +34.86% | -4.46% | -4.46% | 1/1 | 0/1 | -8.63% | -7.67% |
| Masks | 24 | +620.01% | -29.27% | -34.15% | -34.15% | 24/24 | 24/24 | -51.65% | -50.27% |
| OpenMoji | 8 | +356.11% | +99.92% | -10.26% | -10.45% | 8/8 | 8/8 | -54.92% | -49.04% |
| OCR color | 2 | +245.21% | +34.81% | -2.74% | -3.08% | 2/2 | 0/2 | -14.69% | -9.51% |
| Terrain | 8 | +51.59% | +25.59% | +2.39% | -10.93% | 8/8 | 6/8 | -12.98% | -11.50% |
| OCR bilevel | 6 | +782.41% | -7.92% | -14.64% | -14.64% | 6/6 | 6/6 | -36.95% | -28.31% |

## Measurements

| Set | Profile | Bytes | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|--:|--:|--:|--:|--:|
| All | RB8 e1 | 5,874,212 | 0.123 | 0.079 | 56.00 | 22.12 |
| All | RB8 e2 | 3,603,124 | 0.400 | 0.241 | 56.03 | 22.51 |
| All | RB8 e3 | 2,257,941 | 1.619 | 0.652 | 54.34 | 21.71 |
| All | RB8 e4 | 2,148,497 | 2.864 | 0.631 | 54.34 | 21.26 |
| All | JPEG XL e5 | 2,538,533 | 5.853 | 1.693 | 167.25 | 27.54 |
| All | JPEG XL e7 | 2,468,877 | 7.993 | 1.686 | 168.24 | 27.52 |
| All | JPEG XL e10 | 2,327,685 | 368.013 | 1.546 | 967.48 | 92.18 |
| Steel | RB8 e1 | 669,441 | 0.006 | 0.003 | 5.75 | 5.24 |
| Steel | RB8 e2 | 669,441 | 0.006 | 0.003 | 5.27 | 5.26 |
| Steel | RB8 e3 | 381,982 | 0.159 | 0.101 | 5.68 | 5.57 |
| Steel | RB8 e4 | 374,839 | 1.047 | 0.048 | 7.30 | 5.77 |
| Steel | JPEG XL e5 | 385,450 | 0.309 | 0.119 | 8.57 | 6.73 |
| Steel | JPEG XL e7 | 385,551 | 0.574 | 0.126 | 9.60 | 6.73 |
| Steel | JPEG XL e10 | 392,605 | 17.914 | 0.156 | 9.32 | 6.79 |
| DICOM | RB8 e1 | 1,523,369 | 0.021 | 0.006 | 13.40 | 9.17 |
| DICOM | RB8 e2 | 1,523,369 | 0.019 | 0.006 | 13.39 | 9.64 |
| DICOM | RB8 e3 | 780,322 | 0.187 | 0.073 | 14.21 | 7.30 |
| DICOM | RB8 e4 | 760,177 | 0.524 | 0.094 | 14.16 | 7.33 |
| DICOM | JPEG XL e5 | 861,342 | 0.391 | 0.085 | 39.27 | 13.80 |
| DICOM | JPEG XL e7 | 856,839 | 0.766 | 0.094 | 40.28 | 14.21 |
| DICOM | JPEG XL e10 | 808,012 | 26.334 | 0.116 | 74.34 | 13.65 |
| Ultrasound | RB8 e1 | 186,156 | 0.004 | 0.003 | 8.83 | 7.90 |
| Ultrasound | RB8 e2 | 117,058 | 0.024 | 0.019 | 9.30 | 7.14 |
| Ultrasound | RB8 e3 | 82,927 | 0.294 | 0.051 | 11.14 | 10.51 |
| Ultrasound | RB8 e4 | 82,927 | 0.304 | 0.055 | 11.16 | 10.52 |
| Ultrasound | JPEG XL e5 | 90,756 | 0.151 | 0.015 | 28.43 | 14.48 |
| Ultrasound | JPEG XL e7 | 89,819 | 0.212 | 0.016 | 28.36 | 14.58 |
| Ultrasound | JPEG XL e10 | 86,800 | 3.334 | 0.022 | 30.14 | 14.61 |
| Masks | RB8 e1 | 113,063 | 0.012 | 0.010 | 6.39 | 5.54 |
| Masks | RB8 e2 | 11,106 | 0.029 | 0.029 | 6.14 | 5.51 |
| Masks | RB8 e3 | 10,341 | 0.049 | 0.027 | 6.21 | 5.45 |
| Masks | RB8 e4 | 10,341 | 0.050 | 0.026 | 6.21 | 5.27 |
| Masks | JPEG XL e5 | 21,390 | 0.815 | 0.236 | 17.25 | 9.95 |
| Masks | JPEG XL e7 | 20,794 | 0.931 | 0.206 | 17.25 | 9.82 |
| Masks | JPEG XL e10 | 15,703 | 13.366 | 0.221 | 22.89 | 10.18 |
| OpenMoji | RB8 e1 | 241,824 | 0.022 | 0.009 | 12.20 | 7.46 |
| OpenMoji | RB8 e2 | 105,995 | 0.058 | 0.022 | 15.15 | 8.46 |
| OpenMoji | RB8 e3 | 47,581 | 0.029 | 0.026 | 9.86 | 6.65 |
| OpenMoji | RB8 e4 | 47,477 | 0.030 | 0.028 | 10.07 | 6.25 |
| OpenMoji | JPEG XL e5 | 105,312 | 0.555 | 0.144 | 30.55 | 15.08 |
| OpenMoji | JPEG XL e7 | 93,164 | 0.612 | 0.141 | 30.06 | 15.22 |
| OpenMoji | JPEG XL e10 | 53,019 | 19.364 | 0.148 | 39.03 | 18.54 |
| OCR color | RB8 e1 | 618,998 | 0.011 | 0.002 | 13.08 | 8.02 |
| OCR color | RB8 e2 | 241,735 | 0.025 | 0.005 | 16.87 | 9.49 |
| OCR color | RB8 e3 | 174,404 | 0.117 | 0.122 | 12.35 | 8.27 |
| OCR color | RB8 e4 | 173,794 | 0.252 | 0.129 | 12.49 | 8.23 |
| OCR color | JPEG XL e5 | 203,713 | 0.330 | 0.048 | 35.96 | 20.61 |
| OCR color | JPEG XL e7 | 192,061 | 0.523 | 0.058 | 35.92 | 20.75 |
| OCR color | JPEG XL e10 | 179,311 | 10.757 | 0.060 | 46.52 | 21.05 |
| Terrain | RB8 e1 | 927,061 | 0.011 | 0.009 | 6.11 | 5.85 |
| Terrain | RB8 e2 | 768,046 | 0.117 | 0.062 | 6.75 | 5.97 |
| Terrain | RB8 e3 | 626,164 | 0.701 | 0.167 | 7.48 | 5.85 |
| Terrain | RB8 e4 | 544,722 | 0.603 | 0.155 | 11.39 | 6.85 |
| Terrain | JPEG XL e5 | 625,961 | 0.531 | 0.154 | 12.44 | 7.87 |
| Terrain | JPEG XL e7 | 615,523 | 1.103 | 0.163 | 12.63 | 7.90 |
| Terrain | JPEG XL e10 | 611,559 | 44.111 | 0.208 | 19.69 | 8.08 |
| OCR bilevel | RB8 e1 | 1,594,300 | 0.035 | 0.036 | 56.00 | 22.12 |
| OCR bilevel | RB8 e2 | 166,374 | 0.122 | 0.093 | 56.03 | 22.51 |
| OCR bilevel | RB8 e3 | 154,220 | 0.083 | 0.085 | 54.34 | 21.71 |
| OCR bilevel | RB8 e4 | 154,220 | 0.081 | 0.081 | 54.34 | 21.26 |
| OCR bilevel | JPEG XL e5 | 244,609 | 2.770 | 0.891 | 167.25 | 27.54 |
| OCR bilevel | JPEG XL e7 | 215,126 | 3.273 | 0.883 | 168.24 | 27.52 |
| OCR bilevel | JPEG XL e10 | 180,676 | 232.833 | 0.614 | 967.48 | 92.18 |

## Input scope

- [NEU-DET](https://github.com/gg123654/GC10-NET/tree/main/NEU-DET/images/val) validation steel samples. Every tenth sorted path. Decoded JPEG channels were identical, so one Gray8 channel was stored. The JPEG stream itself is outside this comparison.
- [pydicom](https://github.com/pydicom/pydicom/tree/main/src/pydicom/data/test_files) and [pydicom-data](https://github.com/pydicom/pydicom-data) uncompressed samples. Gray16 uses stored 16-bit words, including unused bits. Ultrasound uses decoded RGB8. DICOM metadata and clinical suitability are outside scope.
- [Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/) trimaps. First 24 paths ordered by SHA-256 of the path. Gray8 class IDs 1 through 3 are preserved.
- [OpenMoji](https://github.com/hfg-gmuend/openmoji) palette PNGs expanded to RGBA8 at 618 x 618.
- [Mapzen terrain tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) at zoom 11, Terrarium RGB8 codes without elevation conversion.
- [Tesseract test](https://github.com/tesseract-ocr/test/tree/main/testing) pages. Bilevel TIFFs were expanded to Gray8 (0 and 255), so their raw baseline is eight times the packed bit depth. Two PNGs use RGBA8. The timing covers raster compression only.

This small convenience sample is disjoint from the 342 reference rasters by pixel hash. The total is weighted by input size. Repeated source collections and single-image groups limit generalization. Raw ratios do not measure savings over the original file formats.

## Development suite

342 distinct rasters from the development manifest. Both efforts passed every pixel check. JPEG XL e10 sizes come from the same manifest.

| Effort | Bytes | JPEG XL e10 | Difference | Smaller |
|:--|--:|--:|--:|--:|
| RB8 e3 | 25,761,862 | 27,339,888 | -5.77% | 125 |
| RB8 e4 | 22,000,559 | 27,339,888 | -19.53% | 299 |

## Extended panel

On the 1,000-image development panel, e4 saved **5.57%** in total and was smaller than JPEG XL e10 on **864/1,000** files. This panel was used for tuning. The original 0.7.0 validation set is reused here. It contains 1,000 full PNG rasters from nine repositories. This is a size and recovery check only. Every image was decoded exactly. The final Gray8 scan change was checked separately on all 109 Gray8 images and preserved every archive byte at all four efforts.

| Layout | N | RB8 e4 | JPEG XL e10 | Difference | Smaller |
|:--|--:|--:|--:|--:|--:|
| All | 1000 | 83,658,035 | 88,592,372 | -5.57% | 864 |
| Gray16 | 21 | 323,995 | 387,272 | -16.34% | 21 |
| Gray8 | 109 | 4,388,362 | 4,454,649 | -1.49% | 87 |
| GrayAlpha16 | 8 | 507,012 | 631,744 | -19.74% | 8 |
| GrayAlpha8 | 24 | 286,475 | 301,213 | -4.89% | 20 |
| RGB16 | 13 | 1,506,898 | 1,523,121 | -1.07% | 11 |
| RGB8 | 578 | 70,484,413 | 74,816,858 | -5.79% | 500 |
| RGBA16 | 18 | 578,069 | 684,099 | -15.50% | 17 |
| RGBA8 | 229 | 5,582,811 | 5,793,416 | -3.64% | 200 |

The sources were interleaved after ranking PNG paths within each pinned tree by SHA-256 of `rb8-070-panel-v1/<owner>/<repo>/<path>`. The source files had 512 to 2,000,000 bytes. Each axis had 32 to 4,096 pixels, with 4,096 to 1,048,576 pixels per raster. The selection skipped designated invalid and reference corpus paths, animation, read failures and duplicate rasters. No resizing was applied. Palettes were expanded, 16-bit samples were retained and alpha was preserved. This is a convenience sample. Related images may occur in different sets even with distinct sample hashes.

External input manifest SHA-256 `8e9f5aa3bb3d0b9f235f70a4d3f0894deb364b42f470d2edf89f295cb9b3c22d`. The manifest records source revisions, paths, dimensions, layouts and SHA-256 values for the files and decoded samples. No raster hash overlaps the 74 application or 342 development inputs.
