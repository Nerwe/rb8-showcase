# RB8 0.6.1 · Application benchmarks

![Archive size deltas for all eight datasets](charts/datasets.svg)

74 full rasters, four workers, Windows x64, libjxl 0.13.0 lossless. Profiles measured in separate runs. One pass per profile in fresh processes. All decoded raster bytes were checked. Timings exclude file I/O, process launch, source conversion and metadata. RAM is peak process working set including caller buffers. Totals sum bytes and times and take the largest peak. Negative deltas favor RB8. Small time differences are inconclusive.

Pre-release benchmark DLL SHA-256 `a03b0ed7f15093adbf28229a428008f93cff394b0f8e496b178581c832d80dae`

## Size relative to JPEG XL e10

| Set | N | RB8 e1 | RB8 e2 | RB8 e3 | RB8 e4 | e4 smaller | e4 vs e5 | e4 vs e7 |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| Steel | 18 | +70.51% | +70.51% | -2.71% | -3.81% | 18/18 | -2.03% | -2.05% |
| DICOM | 7 | +88.53% | +88.53% | +88.53% | +1.10% | 5/7 | -5.16% | -4.66% |
| Ultrasound | 1 | +114.47% | +34.86% | +34.86% | -4.46% | 1/1 | -8.63% | -7.67% |
| Masks | 24 | +620.01% | -29.27% | -29.27% | -32.73% | 24/24 | -50.61% | -49.20% |
| OpenMoji | 8 | +356.11% | +99.92% | +89.85% | -5.02% | 6/8 | -52.18% | -45.95% |
| OCR color | 2 | +245.21% | +34.81% | +18.36% | +6.16% | 0/2 | -6.55% | -0.88% |
| Terrain | 8 | +51.59% | +25.59% | +2.39% | -9.65% | 8/8 | -11.73% | -10.23% |
| OCR bilevel | 6 | +782.41% | -7.92% | -7.92% | -8.20% | 5/6 | -32.19% | -22.90% |
| All | 74 | +152.36% | +54.79% | +34.85% | -3.46% | 67/74 | -11.48% | -8.98% |

## RB8 e4 relative to JPEG XL e10

Ratios above 1 mean faster RB8. Memory deltas compare panel peaks. All five counts files with strictly smaller bytes, lower encode and decode time and lower peaks in both operations.

| Set | Encode speed | Decode speed | Enc RAM | Dec RAM | All five |
|:--|--:|--:|--:|--:|--:|
| Steel | 17.75x | 1.86x | -22.43% | -11.74% | 12/18 |
| DICOM | 7.16x | 0.48x | -68.11% | -37.61% | 0/7 |
| Ultrasound | 1.47x | 0.42x | -52.72% | -28.18% | 0/1 |
| Masks | 5.74x | 1.04x | -62.70% | -34.18% | 13/24 |
| OpenMoji | 1.27x | 2.93x | -59.11% | -56.73% | 6/8 |
| OCR color | 4.77x | 0.35x | -49.33% | -47.55% | 0/2 |
| Terrain | 17.09x | 0.50x | -42.90% | -15.66% | 2/8 |
| OCR bilevel | 9.49x | 0.14x | -87.33% | -4.13% | 1/6 |
| All | 6.83x | 0.28x | -87.33% | -4.13% | 34/74 |

## Measurements

| Set | Profile | Bytes | Raw / file | Saved | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|:--|--:|--:|--:|--:|--:|--:|--:|
| Steel | RB8 e1 | 669,441 | 1.08x | 7.02% | 0.007 | 0.004 | 5.67 | 5.18 |
| Steel | RB8 e2 | 669,441 | 1.08x | 7.02% | 0.006 | 0.003 | 5.20 | 5.18 |
| Steel | RB8 e3 | 381,982 | 1.88x | 46.95% | 0.153 | 0.102 | 5.67 | 5.49 |
| Steel | RB8 e4 | 377,628 | 1.91x | 47.55% | 1.009 | 0.084 | 7.23 | 5.99 |
| Steel | JXL e5 | 385,450 | 1.87x | 46.47% | 0.309 | 0.119 | 8.57 | 6.73 |
| Steel | JXL e7 | 385,551 | 1.87x | 46.45% | 0.574 | 0.126 | 9.60 | 6.73 |
| Steel | JXL e10 | 392,605 | 1.83x | 45.47% | 17.914 | 0.156 | 9.32 | 6.79 |
| DICOM | RB8 e1 | 1,523,369 | 2.59x | 61.39% | 0.019 | 0.007 | 13.81 | 9.60 |
| DICOM | RB8 e2 | 1,523,369 | 2.59x | 61.39% | 0.021 | 0.006 | 13.81 | 9.13 |
| DICOM | RB8 e3 | 1,523,369 | 2.59x | 61.39% | 0.022 | 0.006 | 13.81 | 9.61 |
| DICOM | RB8 e4 | 816,873 | 4.83x | 79.30% | 3.677 | 0.240 | 23.71 | 8.52 |
| DICOM | JXL e5 | 861,342 | 4.58x | 78.17% | 0.391 | 0.085 | 39.27 | 13.80 |
| DICOM | JXL e7 | 856,839 | 4.60x | 78.28% | 0.766 | 0.094 | 40.28 | 14.21 |
| DICOM | JXL e10 | 808,012 | 4.88x | 79.52% | 26.334 | 0.116 | 74.34 | 13.65 |
| Ultrasound | RB8 e1 | 186,156 | 4.95x | 79.80% | 0.004 | 0.003 | 9.26 | 7.88 |
| Ultrasound | RB8 e2 | 117,058 | 7.87x | 87.30% | 0.023 | 0.018 | 8.88 | 7.17 |
| Ultrasound | RB8 e3 | 117,058 | 7.87x | 87.30% | 0.706 | 0.018 | 10.89 | 7.16 |
| Ultrasound | RB8 e4 | 82,927 | 11.11x | 91.00% | 2.271 | 0.052 | 14.25 | 10.49 |
| Ultrasound | JXL e5 | 90,756 | 10.15x | 90.15% | 0.151 | 0.015 | 28.43 | 14.48 |
| Ultrasound | JXL e7 | 89,819 | 10.26x | 90.25% | 0.212 | 0.016 | 28.36 | 14.58 |
| Ultrasound | JXL e10 | 86,800 | 10.62x | 90.58% | 3.334 | 0.022 | 30.14 | 14.61 |
| Masks | RB8 e1 | 113,063 | 32.55x | 96.93% | 0.011 | 0.009 | 6.34 | 5.46 |
| Masks | RB8 e2 | 11,106 | 331.33x | 99.70% | 0.028 | 0.030 | 6.07 | 5.22 |
| Masks | RB8 e3 | 11,106 | 331.33x | 99.70% | 0.543 | 0.032 | 6.43 | 5.41 |
| Masks | RB8 e4 | 10,564 | 348.33x | 99.71% | 2.328 | 0.213 | 8.54 | 6.70 |
| Masks | JXL e5 | 21,390 | 172.03x | 99.42% | 0.815 | 0.236 | 17.25 | 9.95 |
| Masks | JXL e7 | 20,794 | 176.96x | 99.43% | 0.931 | 0.206 | 17.25 | 9.82 |
| Masks | JXL e10 | 15,703 | 234.34x | 99.57% | 13.366 | 0.221 | 22.89 | 10.18 |
| OpenMoji | RB8 e1 | 241,824 | 50.54x | 98.02% | 0.020 | 0.008 | 12.17 | 7.44 |
| OpenMoji | RB8 e2 | 105,995 | 115.30x | 99.13% | 0.051 | 0.020 | 15.18 | 8.41 |
| OpenMoji | RB8 e3 | 100,658 | 121.42x | 99.18% | 2.465 | 0.096 | 15.41 | 8.41 |
| OpenMoji | RB8 e4 | 50,357 | 242.70x | 99.59% | 15.226 | 0.050 | 15.96 | 8.02 |
| OpenMoji | JXL e5 | 105,312 | 116.05x | 99.14% | 0.555 | 0.144 | 30.55 | 15.08 |
| OpenMoji | JXL e7 | 93,164 | 131.18x | 99.24% | 0.612 | 0.141 | 30.06 | 15.22 |
| OpenMoji | JXL e10 | 53,019 | 230.51x | 99.57% | 19.364 | 0.148 | 39.03 | 18.54 |
| OCR color | RB8 e1 | 618,998 | 4.10x | 75.62% | 0.011 | 0.002 | 13.50 | 7.98 |
| OCR color | RB8 e2 | 241,735 | 10.50x | 90.48% | 0.024 | 0.005 | 16.82 | 9.45 |
| OCR color | RB8 e3 | 212,233 | 11.96x | 91.64% | 0.540 | 0.074 | 17.13 | 9.22 |
| OCR color | RB8 e4 | 190,363 | 13.34x | 92.50% | 2.258 | 0.171 | 23.57 | 11.04 |
| OCR color | JXL e5 | 203,713 | 12.46x | 91.98% | 0.330 | 0.048 | 35.96 | 20.61 |
| OCR color | JXL e7 | 192,061 | 13.22x | 92.44% | 0.523 | 0.058 | 35.92 | 20.75 |
| OCR color | JXL e10 | 179,311 | 14.16x | 92.94% | 10.757 | 0.060 | 46.52 | 21.05 |
| Terrain | RB8 e1 | 927,061 | 1.70x | 41.06% | 0.013 | 0.007 | 6.51 | 5.58 |
| Terrain | RB8 e2 | 768,046 | 2.05x | 51.17% | 0.121 | 0.067 | 6.75 | 5.77 |
| Terrain | RB8 e3 | 626,164 | 2.51x | 60.19% | 0.661 | 0.171 | 7.43 | 5.60 |
| Terrain | RB8 e4 | 552,550 | 2.85x | 64.87% | 2.581 | 0.416 | 11.24 | 6.82 |
| Terrain | JXL e5 | 625,961 | 2.51x | 60.20% | 0.531 | 0.154 | 12.44 | 7.87 |
| Terrain | JXL e7 | 615,523 | 2.56x | 60.87% | 1.103 | 0.163 | 12.63 | 7.90 |
| Terrain | JXL e10 | 611,559 | 2.57x | 61.12% | 44.111 | 0.208 | 19.69 | 8.08 |
| OCR bilevel | RB8 e1 | 1,594,300 | 32.98x | 96.97% | 0.032 | 0.034 | 56.39 | 22.43 |
| OCR bilevel | RB8 e2 | 166,374 | 316.03x | 99.68% | 0.120 | 0.099 | 56.42 | 22.48 |
| OCR bilevel | RB8 e3 | 166,374 | 316.03x | 99.68% | 7.132 | 0.103 | 71.37 | 22.45 |
| OCR bilevel | RB8 e4 | 165,864 | 317.01x | 99.68% | 24.536 | 4.363 | 122.55 | 88.38 |
| OCR bilevel | JXL e5 | 244,609 | 214.96x | 99.53% | 2.770 | 0.891 | 167.25 | 27.54 |
| OCR bilevel | JXL e7 | 215,126 | 244.41x | 99.59% | 3.273 | 0.883 | 168.24 | 27.52 |
| OCR bilevel | JXL e10 | 180,676 | 291.02x | 99.66% | 232.833 | 0.614 | 967.48 | 92.18 |
| All | RB8 e1 | 5,874,212 | 13.31x | 92.49% | 0.116 | 0.075 | 56.39 | 22.43 |
| All | RB8 e2 | 3,603,124 | 21.70x | 95.39% | 0.394 | 0.249 | 56.42 | 22.48 |
| All | RB8 e3 | 3,138,944 | 24.91x | 95.98% | 12.221 | 0.601 | 71.37 | 22.45 |
| All | RB8 e4 | 2,247,126 | 34.79x | 97.13% | 53.885 | 5.589 | 122.55 | 88.38 |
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

The 342 development rasters are separate from the 74 application inputs. These include crops and derived layouts. JPEG XL timings are historical.

| Panel | N | Profile | Bytes | Ratio | Saved | Size vs JXL e10 | Encode s | Decode s | Enc MiB | Dec MiB |
|:--|--:|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| Main | 64 | RB8 e1 | 8,865,246 | 1.91x | 47.51% | +77.51% | 0.100 | 0.057 | 6.73 | 5.96 |
| Main | 64 | RB8 e2 | 5,489,654 | 3.08x | 67.50% | +9.92% | 0.834 | 0.376 | 9.66 | 6.20 |
| Main | 64 | RB8 e3 | 4,954,259 | 3.41x | 70.67% | -0.80% | 5.544 | 0.830 | 10.44 | 6.18 |
| Main | 64 | RB8 e4 | 4,735,456 | 3.57x | 71.96% | -5.18% | 25.594 | 4.332 | 11.80 | 7.03 |
| Main | 64 | JXL e5 | 5,184,292 | 3.26x | 69.31% | +3.80% | 5.607 | 1.608 | 16.11 | 9.70 |
| Main | 64 | JXL e6 | 5,121,019 | 3.30x | 69.68% | +2.54% | 7.428 | 1.743 | 16.24 | 9.71 |
| Main | 64 | JXL e7 | 5,066,888 | 3.33x | 70.00% | +1.45% | 11.609 | 1.759 | 16.42 | 9.88 |
| Main | 64 | JXL e8 | 5,034,573 | 3.35x | 70.19% | +0.81% | 24.242 | 1.842 | 17.12 | 9.85 |
| Main | 64 | JXL e9 | 5,006,005 | 3.37x | 70.36% | +0.23% | 44.947 | 1.863 | 19.00 | 9.89 |
| Main | 64 | JXL e10 | 4,994,358 | 3.38x | 70.43% | +0.00% | 262.138 | 1.992 | 24.07 | 9.87 |
| Matched | 168 | RB8 e1 | 36,124,682 | 2.29x | 56.27% | +60.67% | 0.407 | 0.219 | 13.88 | 9.70 |
| Matched | 168 | RB8 e2 | 22,755,472 | 3.63x | 72.45% | +1.21% | 1.961 | 0.983 | 13.88 | 8.44 |
| Matched | 168 | RB8 e3 | 21,036,208 | 3.93x | 74.54% | -6.44% | 23.688 | 4.068 | 13.89 | 9.25 |
| Matched | 168 | RB8 e4 | 17,894,505 | 4.62x | 78.34% | -20.41% | 113.527 | 14.571 | 21.57 | 18.18 |
| Matched | 168 | JXL e5 | 23,845,480 | 3.46x | 71.14% | +6.05% | 21.026 | 4.471 | 46.34 | 17.38 |
| Matched | 168 | JXL e7 | 22,948,693 | 3.60x | 72.22% | +2.07% | 53.646 | 4.915 | 45.62 | 17.52 |
| Matched | 168 | JXL e10 | 22,484,245 | 3.67x | 72.78% | +0.00% | 1187.419 | 5.507 | 97.62 | 20.39 |
| All | 342 | RB8 e1 | 46,285,979 | 2.43x | 58.81% | +69.30% | 0.577 | 0.309 | 13.88 | 9.70 |
| All | 342 | RB8 e2 | 30,535,071 | 3.68x | 72.83% | +11.69% | 3.090 | 1.405 | 13.88 | 8.44 |
| All | 342 | RB8 e3 | 27,730,090 | 4.05x | 75.32% | +1.43% | 31.071 | 4.947 | 13.89 | 9.25 |
| All | 342 | RB8 e4 | 22,031,575 | 5.10x | 80.39% | -19.42% | 155.129 | 19.265 | 21.57 | 18.18 |
| All | 342 | JXL e10 | 27,339,888 | 4.11x | 75.67% | +0.00% | n/a | n/a | n/a | n/a |
| Without Kodak | 318 | RB8 e1 | 31,046,930 | 2.71x | 63.06% | +78.59% | 0.443 | 0.222 | 13.88 | 9.36 |
| Without Kodak | 318 | RB8 e2 | 24,096,923 | 3.49x | 71.33% | +38.61% | 2.468 | 1.018 | 13.88 | 8.44 |
| Without Kodak | 318 | RB8 e3 | 21,430,731 | 3.92x | 74.50% | +23.27% | 17.129 | 2.772 | 13.89 | 9.25 |
| Without Kodak | 318 | RB8 e4 | 16,016,178 | 5.25x | 80.95% | -7.87% | 111.705 | 12.473 | 21.57 | 18.18 |
| Without Kodak | 318 | JXL e10 | 17,384,583 | 4.84x | 79.32% | +0.00% | n/a | n/a | n/a | n/a |

Main covers 64 crops. Matched covers 168 images with complete e5, e7 and e10 timing data. Panels overlap. Missing timings are marked n/a.
