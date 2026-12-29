# RB8 0.7.0 · Application benchmarks

74 full rasters, four workers, Windows x64, libjxl 0.13.0 lossless. Fresh processes for each operation. Local optimized build, prior to independent packaging on GitHub Actions. JPEG XL e5, e7 and e10 use stored measurements of the same rasters. RB8 e4 was measured three times. All decoded raster bytes were checked. Timings exclude file I/O, process launch, source conversion and metadata. RAM is peak process working set including caller buffers. Totals sum bytes and times and take the largest peak. Negative deltas favor RB8. Small time differences are inconclusive.

Measured Windows DLL SHA-256 `74380b5f3c44ffaafeb43499dc189512e1457c71421fae302df50c9b3c699a95`

## Release checks

RB8 0.7.0 e4 vs stored JPEG XL e10 on 74 images. Each RB8 pass used four workers, a new process per operation and the same DLL. The detailed tables below use pass 1. The last row aggregates the median of each metric for each file. All passes use the same JPEG XL reference.

| Run | Bytes | Encode s | Decode s | Enc MiB | Dec MiB | Faster decode | All five |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Original order | 2,186,925 | 10.895 | 0.767 | 56.02 | 21.62 | 64/74 | 62/74 |
| Reverse order | 2,186,925 | 11.565 | 0.850 | 56.53 | 21.64 | 63/74 | 60/74 |
| Shuffled (seed 700) | 2,186,925 | 10.790 | 0.800 | 56.03 | 21.63 | 64/74 | 61/74 |
| Per-file medians | 2,186,925 | 10.849 | 0.787 | 56.03 | 21.63 | 64/74 | 61/74 |

All three passes met the e4 targets of 2,200,000 bytes, 12 s encode, 1.30 s decode, 64/32 MiB peak encode/decode, 71 smaller files, eight smaller group totals and 60 strict five-metric wins. The second pass reached the threshold of 60 exactly. Timing and working set vary across runs.

JPEG XL e10 produced smaller files for `693_UNCR.dcm` (+3,020 B for RB8), `1F420.png` (+402 B for RB8), `phototest.tif` (+677 B for RB8).

The six bilevel pages account for 232.833 s of JPEG XL e10 encoding. Removing them changes the comparison as follows.

| Remaining 68 | Bytes | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|--:|--:|--:|--:|
| RB8 e4 | 2,024,192 | 10.629 | 0.662 | 22.11 | 10.51 |
| JPEG XL e10 | 2,147,009 | 135.180 | 0.931 | 74.34 | 21.05 |

On these 68, e4 is -5.72% by size, 12.72× as fast at encoding and 1.41× as fast at decoding. On the full panel, e4 decodes DICOM, ultrasound and color OCR more slowly than e10. JPEG XL e7 encodes the full panel faster than RB8 e4.

Both Windows and Linux C libraries produced identical archives for all 296 combinations of application image and RB8 effort. Both decoded the other build’s output exactly. Windows CLI and C output matched on all 148 e3/e4 cases for metadata-free PNG inputs rebuilt from the rasters. Cross-platform equality here does not guarantee a canonical bitstream for every build.

## Size relative to JPEG XL e10

| Set | N | RB8 e1 | RB8 e2 | RB8 e3 | RB8 e4 | e4 smaller | e4 vs e5 | e4 vs e7 |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| Steel | 18 | +70.51% | +70.51% | -2.71% | -4.53% | 18/18 | -2.75% | -2.78% |
| DICOM | 7 | +88.53% | +88.53% | +4.32% | -2.60% | 6/7 | -8.63% | -8.15% |
| Ultrasound | 1 | +114.47% | +34.86% | +34.86% | -4.46% | 1/1 | -8.63% | -7.67% |
| Masks | 24 | +620.01% | -29.27% | -34.15% | -34.15% | 24/24 | -51.65% | -50.27% |
| OpenMoji | 8 | +356.11% | +99.92% | -5.02% | -5.11% | 7/8 | -52.23% | -46.00% |
| OCR color | 2 | +245.21% | +34.81% | -2.58% | -2.91% | 2/2 | -14.54% | -9.36% |
| Terrain | 8 | +51.59% | +25.59% | +2.39% | -10.93% | 8/8 | -12.98% | -11.50% |
| OCR bilevel | 6 | +782.41% | -7.92% | -9.93% | -9.93% | 5/6 | -33.47% | -24.35% |
| All | 74 | +152.36% | +54.79% | +1.66% | -6.05% | 71/74 | -13.85% | -11.42% |

## RB8 e4 relative to JPEG XL e10

Ratios above 1 mean faster RB8. Memory deltas compare panel peaks. All five counts files with strictly smaller bytes, lower encode and decode time and lower peaks in both operations.

| Set | Encode speed | Decode speed | Enc RAM | Dec RAM | All five |
|:--|--:|--:|--:|--:|--:|
| Steel | 16.82x | 3.40x | -21.97% | -11.45% | 16/18 |
| DICOM | 16.95x | 0.56x | -75.58% | -39.64% | 4/7 |
| Ultrasound | 1.42x | 0.42x | -52.32% | -28.07% | 0/1 |
| Masks | 263.99x | 8.08x | -73.01% | -48.68% | 24/24 |
| OpenMoji | 476.47x | 4.94x | -74.33% | -64.17% | 7/8 |
| OCR color | 3.91x | 0.40x | -52.47% | -57.81% | 0/2 |
| Terrain | 15.63x | 1.41x | -41.73% | -15.13% | 6/8 |
| OCR bilevel | 874.92x | 5.87x | -94.21% | -76.54% | 5/6 |
| All | 33.78x | 2.01x | -94.21% | -76.54% | 62/74 |

## Measurements

| Set | Profile | Bytes | Raw / file | Saved | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|:--|--:|--:|--:|--:|--:|--:|--:|
| Steel | RB8 e1 | 669,441 | 1.08x | 7.02% | 0.006 | 0.003 | 5.73 | 5.20 |
| Steel | RB8 e2 | 669,441 | 1.08x | 7.02% | 0.006 | 0.003 | 5.26 | 5.21 |
| Steel | RB8 e3 | 381,982 | 1.88x | 46.95% | 0.148 | 0.105 | 5.71 | 5.51 |
| Steel | RB8 e4 | 374,839 | 1.92x | 47.94% | 1.065 | 0.046 | 7.27 | 6.01 |
| Steel | JXL e5 | 385,450 | 1.87x | 46.47% | 0.309 | 0.119 | 8.57 | 6.73 |
| Steel | JXL e7 | 385,551 | 1.87x | 46.45% | 0.574 | 0.126 | 9.60 | 6.73 |
| Steel | JXL e10 | 392,605 | 1.83x | 45.47% | 17.914 | 0.156 | 9.32 | 6.79 |
| DICOM | RB8 e1 | 1,523,369 | 2.59x | 61.39% | 0.019 | 0.006 | 13.84 | 9.62 |
| DICOM | RB8 e2 | 1,523,369 | 2.59x | 61.39% | 0.020 | 0.006 | 13.39 | 9.62 |
| DICOM | RB8 e3 | 842,928 | 4.68x | 78.64% | 0.134 | 0.074 | 14.12 | 7.28 |
| DICOM | RB8 e4 | 786,966 | 5.01x | 80.05% | 1.553 | 0.207 | 18.15 | 8.24 |
| DICOM | JXL e5 | 861,342 | 4.58x | 78.17% | 0.391 | 0.085 | 39.27 | 13.80 |
| DICOM | JXL e7 | 856,839 | 4.60x | 78.28% | 0.766 | 0.094 | 40.28 | 14.21 |
| DICOM | JXL e10 | 808,012 | 4.88x | 79.52% | 26.334 | 0.116 | 74.34 | 13.65 |
| Ultrasound | RB8 e1 | 186,156 | 4.95x | 79.80% | 0.004 | 0.003 | 8.82 | 7.89 |
| Ultrasound | RB8 e2 | 117,058 | 7.87x | 87.30% | 0.024 | 0.026 | 9.53 | 7.14 |
| Ultrasound | RB8 e3 | 117,058 | 7.87x | 87.30% | 0.695 | 0.021 | 10.67 | 7.19 |
| Ultrasound | RB8 e4 | 82,927 | 11.11x | 91.00% | 2.344 | 0.052 | 14.37 | 10.51 |
| Ultrasound | JXL e5 | 90,756 | 10.15x | 90.15% | 0.151 | 0.015 | 28.43 | 14.48 |
| Ultrasound | JXL e7 | 89,819 | 10.26x | 90.25% | 0.212 | 0.016 | 28.36 | 14.58 |
| Ultrasound | JXL e10 | 86,800 | 10.62x | 90.58% | 3.334 | 0.022 | 30.14 | 14.61 |
| Masks | RB8 e1 | 113,063 | 32.55x | 96.93% | 0.010 | 0.009 | 6.37 | 5.49 |
| Masks | RB8 e2 | 11,106 | 331.33x | 99.70% | 0.030 | 0.031 | 6.12 | 5.29 |
| Masks | RB8 e3 | 10,341 | 355.85x | 99.72% | 0.051 | 0.029 | 6.19 | 5.41 |
| Masks | RB8 e4 | 10,341 | 355.85x | 99.72% | 0.051 | 0.027 | 6.18 | 5.23 |
| Masks | JXL e5 | 21,390 | 172.03x | 99.42% | 0.815 | 0.236 | 17.25 | 9.95 |
| Masks | JXL e7 | 20,794 | 176.96x | 99.43% | 0.931 | 0.206 | 17.25 | 9.82 |
| Masks | JXL e10 | 15,703 | 234.34x | 99.57% | 13.366 | 0.221 | 22.89 | 10.18 |
| OpenMoji | RB8 e1 | 241,824 | 50.54x | 98.02% | 0.021 | 0.008 | 12.20 | 7.45 |
| OpenMoji | RB8 e2 | 105,995 | 115.30x | 99.13% | 0.054 | 0.019 | 15.32 | 8.45 |
| OpenMoji | RB8 e3 | 50,357 | 242.70x | 99.59% | 0.031 | 0.030 | 10.01 | 6.65 |
| OpenMoji | RB8 e4 | 50,311 | 242.92x | 99.59% | 0.041 | 0.030 | 10.02 | 6.64 |
| OpenMoji | JXL e5 | 105,312 | 116.05x | 99.14% | 0.555 | 0.144 | 30.55 | 15.08 |
| OpenMoji | JXL e7 | 93,164 | 131.18x | 99.24% | 0.612 | 0.141 | 30.06 | 15.22 |
| OpenMoji | JXL e10 | 53,019 | 230.51x | 99.57% | 19.364 | 0.148 | 39.03 | 18.54 |
| OCR color | RB8 e1 | 618,998 | 4.10x | 75.62% | 0.011 | 0.003 | 13.53 | 8.01 |
| OCR color | RB8 e2 | 241,735 | 10.50x | 90.48% | 0.028 | 0.005 | 17.05 | 9.77 |
| OCR color | RB8 e3 | 174,689 | 14.53x | 93.12% | 0.744 | 0.198 | 18.59 | 8.84 |
| OCR color | RB8 e4 | 174,086 | 14.58x | 93.14% | 2.754 | 0.152 | 22.11 | 8.88 |
| OCR color | JXL e5 | 203,713 | 12.46x | 91.98% | 0.330 | 0.048 | 35.96 | 20.61 |
| OCR color | JXL e7 | 192,061 | 13.22x | 92.44% | 0.523 | 0.058 | 35.92 | 20.75 |
| OCR color | JXL e10 | 179,311 | 14.16x | 92.94% | 10.757 | 0.060 | 46.52 | 21.05 |
| Terrain | RB8 e1 | 927,061 | 1.70x | 41.06% | 0.012 | 0.008 | 6.11 | 5.59 |
| Terrain | RB8 e2 | 768,046 | 2.05x | 51.17% | 0.129 | 0.066 | 6.71 | 5.78 |
| Terrain | RB8 e3 | 626,164 | 2.51x | 60.19% | 0.699 | 0.164 | 7.55 | 5.64 |
| Terrain | RB8 e4 | 544,722 | 2.89x | 65.37% | 2.821 | 0.148 | 11.47 | 6.86 |
| Terrain | JXL e5 | 625,961 | 2.51x | 60.20% | 0.531 | 0.154 | 12.44 | 7.87 |
| Terrain | JXL e7 | 615,523 | 2.56x | 60.87% | 1.103 | 0.163 | 12.63 | 7.90 |
| Terrain | JXL e10 | 611,559 | 2.57x | 61.12% | 44.111 | 0.208 | 19.69 | 8.08 |
| OCR bilevel | RB8 e1 | 1,594,300 | 32.98x | 96.97% | 0.038 | 0.038 | 56.45 | 22.47 |
| OCR bilevel | RB8 e2 | 166,374 | 316.03x | 99.68% | 0.141 | 0.119 | 56.46 | 22.50 |
| OCR bilevel | RB8 e3 | 162,733 | 323.11x | 99.69% | 0.273 | 0.098 | 56.05 | 21.64 |
| OCR bilevel | RB8 e4 | 162,733 | 323.11x | 99.69% | 0.266 | 0.105 | 56.02 | 21.62 |
| OCR bilevel | JXL e5 | 244,609 | 214.96x | 99.53% | 2.770 | 0.891 | 167.25 | 27.54 |
| OCR bilevel | JXL e7 | 215,126 | 244.41x | 99.59% | 3.273 | 0.883 | 168.24 | 27.52 |
| OCR bilevel | JXL e10 | 180,676 | 291.02x | 99.66% | 232.833 | 0.614 | 967.48 | 92.18 |
| All | RB8 e1 | 5,874,212 | 13.31x | 92.49% | 0.123 | 0.077 | 56.45 | 22.47 |
| All | RB8 e2 | 3,603,124 | 21.70x | 95.39% | 0.432 | 0.275 | 56.46 | 22.50 |
| All | RB8 e3 | 2,366,252 | 33.04x | 96.97% | 2.775 | 0.718 | 56.05 | 21.64 |
| All | RB8 e4 | 2,186,925 | 35.75x | 97.20% | 10.895 | 0.767 | 56.02 | 21.62 |
| All | JXL e5 | 2,538,533 | 30.80x | 96.75% | 5.853 | 1.693 | 167.25 | 27.54 |
| All | JXL e7 | 2,468,877 | 31.67x | 96.84% | 7.993 | 1.686 | 168.24 | 27.52 |
| All | JXL e10 | 2,327,685 | 33.59x | 97.02% | 368.013 | 1.546 | 967.48 | 92.18 |

## Input scope

- [NEU-DET](https://github.com/gg123654/GC10-NET/tree/main/NEU-DET/images/val) validation steel samples. Every tenth sorted path. Decoded JPEG channels were identical, so one Gray8 channel was stored. The JPEG stream itself is outside this comparison.
- [pydicom](https://github.com/pydicom/pydicom/tree/main/src/pydicom/data/test_files) and [pydicom-data](https://github.com/pydicom/pydicom-data) uncompressed samples. Gray16 uses stored 16-bit words, including unused bits. Ultrasound uses decoded RGB8. DICOM metadata and clinical suitability are outside scope.
- [Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/) trimaps. First 24 paths ordered by SHA-256 of the path. Gray8 class IDs 1 through 3 are preserved.
- [OpenMoji](https://github.com/hfg-gmuend/openmoji) palette PNGs expanded to RGBA8 at 618 x 618.
- [Mapzen terrain tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) at zoom 11, Terrarium RGB8 codes without elevation conversion.
- [Tesseract test](https://github.com/tesseract-ocr/test/tree/main/testing) pages. Bilevel TIFFs were expanded to Gray8 (0 and 255), so their raw baseline is eight times the packed bit depth. Two PNGs use RGBA8. The timing covers raster compression only.

This small convenience sample is disjoint from the 342 reference rasters by pixel hash. The total is weighted by input size. Repeated source collections and single-image groups limit generalization. Raw ratios do not measure savings over the original file formats.

## Development suite

342 distinct reference rasters, including crops. All four efforts were decoded and checked byte for byte. JPEG XL e10 sizes come from the pinned development manifest. This run checked sizes and correctness only. The groups below do not overlap.

| Source | N | e1 bytes | e2 bytes | e3 bytes | e4 bytes | JXL e10 bytes | e4 vs e10 | e4 smaller |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| All | 342 | 46,285,979 | 30,535,071 | 26,728,162 | 22,020,989 | 27,339,888 | -19.45% | 297/342 |
| Camera | 6 | 4,463,634 | 4,463,634 | 4,463,634 | 3,246,096 | 3,415,729 | -4.97% | 6/6 |
| Color16 | 14 | 430,302 | 430,302 | 430,302 | 239,465 | 255,172 | -6.16% | 14/14 |
| Derived | 8 | 458,028 | 458,028 | 375,836 | 213,072 | 215,271 | -1.02% | 7/8 |
| Kivy_examples-2.3.1 | 8 | 310,031 | 273,724 | 262,830 | 40,941 | 62,229 | -34.21% | 8/8 |
| Kodak | 24 | 15,239,049 | 6,438,148 | 6,299,359 | 6,015,397 | 9,955,305 | -39.58% | 24/24 |
| PNGImg (GrayAlpha8) | 9 | 490,165 | 490,165 | 246,108 | 187,020 | 190,610 | -1.88% | 6/9 |
| PNGImg (QOI) | 27 | 2,561,541 | 1,523,289 | 1,216,599 | 1,035,722 | 1,117,708 | -7.34% | 22/27 |
| Sector43 | 43 | 6,178,258 | 4,985,541 | 3,372,655 | 3,247,606 | 3,457,800 | -6.08% | 37/43 |
| arcade-3.3.2 | 24 | 112,146 | 92,491 | 89,768 | 18,095 | 49,722 | -63.61% | 24/24 |
| gymnasium-1.4.0 | 8 | 13,938 | 5,595 | 4,712 | 2,495 | 3,095 | -19.39% | 8/8 |
| icon_512 | 19 | 640,153 | 512,428 | 472,934 | 136,337 | 191,078 | -28.65% | 6/19 |
| icon_64 | 11 | 77,440 | 63,197 | 55,722 | 34,663 | 39,849 | -13.01% | 11/11 |
| photo_tecnick | 27 | 3,220,132 | 2,316,061 | 2,248,068 | 2,072,636 | 2,206,867 | -6.08% | 25/27 |
| photo_wikipedia | 27 | 3,515,499 | 2,617,778 | 2,571,720 | 2,373,710 | 2,565,500 | -7.48% | 26/27 |
| pygame_ce-2.5.5 | 3 | 26,338 | 9,074 | 8,490 | 7,093 | 11,420 | -37.89% | 3/3 |
| pymunk-7.4.0 | 1 | 13,987 | 4,310 | 4,310 | 3,865 | 4,469 | -13.52% | 1/1 |
| pyxel-3.0.8 | 6 | 282,989 | 34,021 | 33,824 | 33,024 | 40,271 | -18.00% | 6/6 |
| scikit_learn-1.10.0 | 2 | 598,399 | 576,372 | 387,340 | 368,310 | 441,176 | -16.52% | 2/2 |
| screenshot_game | 11 | 570,614 | 476,981 | 444,973 | 245,955 | 241,711 | +1.76% | 8/11 |
| textures_pk | 11 | 932,019 | 766,914 | 455,105 | 393,366 | 402,677 | -2.31% | 8/11 |
| textures_pk02 | 8 | 1,463,982 | 1,329,554 | 1,217,711 | 462,559 | 677,633 | -31.74% | 7/8 |
| textures_plants | 27 | 3,829,028 | 2,186,144 | 1,769,949 | 1,418,257 | 1,522,641 | -6.86% | 21/27 |
| ursina-8.3.0 | 18 | 858,307 | 481,320 | 296,213 | 225,305 | 271,955 | -17.15% | 17/18 |

| Regression vs 0.6.1 | Stored bytes | Current bytes | Smaller | Equal | Larger |
|:--|--:|--:|--:|--:|--:|
| e3 | 27,730,090 | 26,728,162 | 14 | 328 | 0 |
| e4 | 22,031,575 | 22,020,989 | 14 | 328 | 0 |

The e1 and e2 totals are unchanged from 0.6.1. No per-file equality claim is made for these two levels.

The screenshot group contains 11 crops. Its eight RGB8 samples totaled 124,169 bytes at e4 vs 135,094 for JPEG XL e10. One RGB16 sample added 13,778 bytes relative to e10. The full group remains 4,244 bytes larger.

## Independent validation

A fixed panel of 1,000 full static PNG rasters from nine repositories spans eight pixel formats and 194,675,904 pixels. The image list and RB8 build were frozen before measuring these inputs. The check compared decoded sample bytes for each profile. The jobs ran concurrently, so timing and RAM are excluded.

| Profile | Bytes | vs JPEG XL e10 | Smaller files | Ties | Larger files | Exact |
|:--|--:|--:|--:|--:|--:|--:|
| RB8 e1 | 156,833,670 | +77.03% | 2 | 0 | 998 | 1,000/1,000 |
| RB8 e2 | 104,881,667 | +18.39% | 425 | 0 | 575 | 1,000/1,000 |
| RB8 e3 | 94,965,280 | +7.19% | 496 | 0 | 504 | 1,000/1,000 |
| RB8 e4 | 84,104,390 | -5.07% | 859 | 0 | 141 | 1,000/1,000 |
| JPEG XL e7 | 92,967,723 | +4.94% | 25 | 5 | 970 | 1,000/1,000 |
| JPEG XL e10 | 88,592,372 | +0.00% | — | — | — | 1,000/1,000 |

| Effort | vs JPEG XL e7 | Smaller files | Ties | Larger files |
|:--|--:|--:|--:|--:|
| RB8 e1 | +68.70% | 5 | 0 | 995 |
| RB8 e2 | +12.82% | 526 | 1 | 473 |
| RB8 e3 | +2.15% | 632 | 1 | 367 |
| RB8 e4 | -9.53% | 984 | 0 | 16 |

| Pixel format | N | e4 bytes | JPEG XL e10 bytes | e4 vs reference | e4 smaller |
|:--|--:|--:|--:|--:|--:|
| Gray16 | 21 | 323,995 | 387,272 | -16.34% | 21/21 |
| Gray8 | 109 | 4,388,362 | 4,454,649 | -1.49% | 87/109 |
| GrayAlpha16 | 8 | 507,012 | 631,744 | -19.74% | 8/8 |
| GrayAlpha8 | 24 | 286,475 | 301,213 | -4.89% | 20/24 |
| RGB16 | 13 | 1,506,898 | 1,523,121 | -1.07% | 11/13 |
| RGB8 | 578 | 70,856,566 | 74,816,858 | -5.29% | 498/578 |
| RGBA16 | 18 | 578,069 | 684,099 | -15.50% | 17/18 |
| RGBA8 | 229 | 5,657,013 | 5,793,416 | -2.35% | 197/229 |

| Source | N | e4 bytes | JPEG XL e10 bytes | e4 vs reference | e4 smaller |
|:--|--:|--:|--:|--:|--:|
| [ImageMagick/ImageMagick](https://github.com/ImageMagick/ImageMagick) | 30 | 177,155 | 217,346 | -18.49% | 28/30 |
| [godotengine/godot-demo-projects](https://github.com/godotengine/godot-demo-projects) | 171 | 8,602,019 | 8,947,837 | -3.86% | 147/171 |
| [imazen/codec-corpus](https://github.com/imazen/codec-corpus) | 170 | 36,614,204 | 38,172,793 | -4.08% | 165/170 |
| [libvips/libvips](https://github.com/libvips/libvips) | 15 | 1,433,921 | 1,458,510 | -1.69% | 14/15 |
| [opencv/opencv](https://github.com/opencv/opencv) | 152 | 5,869,570 | 6,210,610 | -5.49% | 126/152 |
| [opencv/opencv_extra](https://github.com/opencv/opencv_extra) | 186 | 27,955,701 | 29,710,306 | -5.91% | 138/186 |
| [oxipng/oxipng](https://github.com/oxipng/oxipng) | 79 | 2,101,473 | 2,407,501 | -12.71% | 66/79 |
| [python-pillow/Pillow](https://github.com/python-pillow/Pillow) | 181 | 973,350 | 1,082,852 | -10.11% | 167/181 |
| [scikit-image/scikit-image](https://github.com/scikit-image/scikit-image) | 16 | 376,997 | 384,617 | -1.98% | 8/16 |

RB8 e4 produced **5.07% fewer bytes** than JPEG XL e10 in total and was smaller on **859/1,000** files. The median per-file size difference was -7.58%. The mix of sources affects both measures.

The sources were interleaved after ranking PNG paths within each pinned tree by SHA-256 of `rb8-070-panel-v1/<owner>/<repo>/<path>`. The source files had 512 to 2,000,000 bytes. Each axis had 32 to 4,096 pixels, with 4,096 to 1,048,576 pixels per raster. The selection skipped designated invalid and reference corpus paths, animation, read failures and duplicate rasters. No resizing was applied. Palettes were expanded, 16-bit samples were retained and alpha was preserved. This is a convenience sample. Related images may occur in different sets even with distinct sample hashes.

External input manifest SHA-256 `8e9f5aa3bb3d0b9f235f70a4d3f0894deb364b42f470d2edf89f295cb9b3c22d`. The manifest records source revisions, paths, dimensions, layouts and SHA-256 values for the files and decoded samples. No raster hash overlaps the 74 application or 342 development inputs.
