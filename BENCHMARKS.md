# RB8 lossless benchmark results

[Evaluation packages for version 0.5.0](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.5.0)

## Gray8 photographs and textures

The final test used 24 previously unseen 512 × 512 photographs from [BOSSBase 1.01](https://dde.binghamton.edu/download/ImageDB/BOSSbase_1.01.zip) and 12 previously unseen 576 × 576 texture patches from distinct [Kylberg v1](https://kylberg.org/kylberg-texture-dataset-v-1-0/) classes. An earlier 36-file sample informed model design and is excluded. The test measures generalization to new files from known collections. [Image names, SHA-256 digests and per-file results](gray8-results.csv)

| Profile | Trials per file | Bytes | Encode ms | Decode ms | Encode MiB | Decode MiB |
|---|---:|---:|---:|---:|---:|---:|
| RB8 e4 | 3 | 4,530,804 | 98.827 | 139.126 | 6.625 | 5.734 |
| RB8 e3 | 3 | 9,171,886 | 53.423 | 20.430 | 6.773 | 6.004 |
| JPEG XL e5 | 3 | 4,736,101 | 2,186.412 | 469.626 | 25.734 | 11.227 |
| JPEG XL e7 | 1 | 4,692,660 | 4,679.263 | 512.513 | 25.316 | 11.312 |
| JPEG XL e10 | 1 | 4,553,548 | 111,980.385 | 597.665 | 32.117 | 11.605 |

RB8 e4 produced 23 smaller files than JPEG XL e10. On those same 23 inputs it also encoded and decoded faster and had lower peak working sets in both directions than JPEG XL e5. The photo total was 3,253 bytes larger than e10 (+0.12%). The texture total was 25,997 bytes smaller (-1.39%).

### Test conditions

- Windows x64, Ryzen 7 250, four workers configured, RB8 0.5.0 development build and libjxl 0.13.0 in lossless mode. All decoded samples matched the original Gray8 pixels. Metadata was excluded.
- Each direction used one in-memory call in a fresh process. Times include codec setup and exclude process launch, file I/O and caller buffer allocation. Totals sum per-image median times. Peaks are the largest process working sets, including caller buffers. JPEG XL e7 and e10 were measured once per input to compare sizes. Their times are single-run observations.
- Against the preceding development model, RB8 e4 reduced total bytes by 3.36% but took 5.5% longer to encode and 2.5% longer to decode. A second five-run comparison measured 3.2% and 1.5% longer times. Peak memory changes varied in direction.
- In 20,000 paired bootstrap resamples within each group, the central 95% of size changes relative to e10 ranged from -0.39% to +0.68% on photos and from -1.87% to -0.88% on textures. These results do not establish a general photo advantage.

### Release verification

The Windows and Linux x64 release libraries each reproduced all 175 Gray8 reference archives byte for byte at effort 4. Every decoded pixel matched. The Windows CLI also matched the reference files. In a separate test, the two libraries produced identical archives and decoded each other's output for 64 cases across eight sample layouts, two input patterns and four efforts. The release workflow passed both C ABI tests and five minutes of decoder fuzzing under AddressSanitizer. The 175 Gray8 files include the 36 held-out files and 139 development or previously evaluated files. Linux verification used WSL on x64.

The following sections retain measurements from earlier versions.

## RGB8 effort comparison

The 0.4.0 encoder and JPEG XL processed the same five inputs. Times are totals across the five images. Memory is the highest process working set of any one operation in MiB. Smaller values are better in all five columns. RB8 offers levels e1 through e4. JPEG XL levels use libjxl 0.13.0.

| Codec and setting | Total bytes | Encode (s) | Decode (s) | Encode peak (MiB) | Decode peak (MiB) |
|---|---:|---:|---:|---:|---:|
| RB8 e1 | 5,686,891 | 0.0474 | 0.0318 | 21.97 | 14.03 |
| RB8 e2 | 3,624,447 | 0.7744 | 0.5766 | 22.09 | 9.62 |
| RB8 e3 | 3,576,190 | 0.7809 | 0.5505 | 22.08 | 9.62 |
| RB8 e4 | 3,576,190 | 1.0522 | 0.5519 | 22.69 | 9.62 |
| JPEG XL e1 | 4,822,749 | 0.0596 | 0.0903 | 14.05 | 16.09 |
| JPEG XL e2 | 4,415,644 | 0.2689 | 0.1070 | 65.70 | 16.24 |
| JPEG XL e3 | 4,094,054 | 0.4108 | 0.2865 | 65.70 | 16.34 |
| JPEG XL e4 | 4,062,501 | 0.8534 | 0.3339 | 65.69 | 16.41 |
| JPEG XL e5 | 3,940,289 | 1.1770 | 0.3599 | 68.21 | 16.46 |
| JPEG XL e6 | 3,893,652 | 1.7343 | 0.4345 | 68.32 | 16.39 |
| JPEG XL e7 | 3,851,625 | 2.8454 | 0.4744 | 68.17 | 16.65 |
| JPEG XL e8 | 3,833,134 | 5.6606 | 0.4340 | 67.77 | 16.73 |
| JPEG XL e9 | 3,834,065 | 12.6503 | 0.4699 | 70.06 | 16.62 |
| JPEG XL e10 | 3,739,709 | 146.3139 | 0.5667 | 205.07 | 16.88 |

### Integrated RB8 e3 versus high-effort JPEG XL

Speed ratios divide JPEG XL time by RB8 e3 time. A negative size or memory change favors RB8 e3. The last column counts images where RB8 e3 produced a strictly smaller file.

| Reference | Size change | Encode speed | Decode speed | Encode peak change | Decode peak change | Smaller files |
|---|---:|---:|---:|---:|---:|---:|
| JPEG XL e7 | -7.15% | 3.64× | 0.86× | -67.61% | -42.21% | 4/5 |
| JPEG XL e8 | -6.70% | 7.25× | 0.79× | -67.42% | -42.48% | 4/5 |
| JPEG XL e9 | -6.73% | 16.20× | 0.85× | -68.49% | -42.10% | 4/5 |
| JPEG XL e10 | -4.37% | 187.37× | 1.03× | -89.23% | -42.99% | 4/5 |

### How the image mix affects size

| Input | RB8 e3 bytes | JPEG XL e7 | JPEG XL e8 | JPEG XL e9 | JPEG XL e10 | RB8 e3 vs e10 |
|---|---:|---:|---:|---:|---:|---:|
| RGB_OR_1200x1200_001.png | 976,472 | 1,036,161 | 1,029,311 | 1,022,674 | 1,004,248 | -2.77% |
| 001.png | 970,196 | 1,068,717 | 1,057,804 | 1,056,983 | 1,043,596 | -7.03% |
| 3dcursedlabyrinth-mazegame.png | 9,084 | 8,565 | 8,446 | 8,283 | 7,689 | +18.14% |
| clover.png | 1,557,842 | 1,668,305 | 1,667,171 | 1,675,510 | 1,612,793 | -3.41% |
| her_floor_1.png | 62,596 | 69,877 | 70,402 | 70,615 | 71,383 | -12.31% |

### Scope and verification

- One timed run per image and setting on Windows x64, AMD Ryzen 7 250. Each encode and decode used a fresh process. Process startup, input file reads, output file writes and external verification were excluded from the timer. Memory includes the runtime, input and output buffers and host executable. Small differences can reflect scheduling.
- The five RGB8 images consist of two photographs, a game screenshot and two textures. No source file metadata was included. The controller verified every decoded byte and all input hashes.
- JPEG XL used three pool workers and the calling thread. The standard RB8 paths used a Rayon limit of four. These are elapsed times with different parallelism. Effort values are specific to each encoder.
- RB8 rows use the new cumulative RGB8 ladder. RB8 e2 retains the fast candidate, e3 adds grid and palette candidates and e4 adds the compact filter. Each RB8 level was measured again after integration, separately from the JPEG XL run. Differences between runs can reflect system load.
- This panel is separate from the 32-image comparison. On that panel, RB8 e3 used 40,339,660 bytes versus 43,679,605 at e7 and 42,385,132 at e10. Only e7 has JPEG XL timing and memory measurements for all 32 images. The five-image measurements above cannot fill the missing timings for that larger panel.


### Separate 32-image comparison

All four integrated levels ran once per input. JPEG XL e7 values are two-round observations from the earlier 32-image comparison on the same pixels. JPEG XL e10 has verified sizes only. e8 and e9 were timed on the five inputs above.

| Setting | Total bytes | Encode (s) | Decode (s) | Encode peak (MiB) | Decode peak (MiB) |
|---|---:|---:|---:|---:|---:|
| RB8 e1 | 59,356,357 | 0.4500 | 0.3130 | 24.80 | 15.08 |
| RB8 e2 | 40,339,660 | 8.6002 | 5.4126 | 24.79 | 10.46 |
| RB8 e3 | 40,339,660 | 8.3749 | 5.3155 | 24.73 | 10.41 |
| RB8 e4 | 40,339,660 | 10.8689 | 5.3913 | 24.74 | 10.42 |
| JPEG XL e7 | 43,679,605 | 28.3189 | 4.4184 | 69.13 | 17.85 |
| JPEG XL e10 | 42,385,132 | — | — | — | — |

### Worker limit check

The main RB8 timings use a four-worker limit. A separate e3 run removed the environment override, allowing the codec to schedule all six independent bands. The 37 frame hashes matched the four-worker results. JPEG XL was not reconfigured.

| Inputs | Setting | Total bytes | Encode (s) | Decode (s) | Encode peak (MiB) | Decode peak (MiB) |
|---|---|---:|---:|---:|---:|---:|
| 5 | RB8 e3 default workers | 3,576,190 | 0.5163 | 0.3100 | 22.17 | 9.86 |
| 32 | RB8 e3 default workers | 40,339,660 | 5.7343 | 3.0795 | 24.93 | 10.68 |

## Historical panels

The following development measurements cover earlier builds. They use different input sets and timing methods from the RGB8 effort comparison above.

## RGBA8 development results

**Combined size result.** Across 630 RGBA8 images, RB8 e4 totals 234,740,262 bytes and JPEG XL e7 totals 230,243,898 bytes. RB8 is 1.95% larger in aggregate, with 124 smaller archives. Size and pixel recovery were checked on all images. RB8 performance was also measured separately on the 90 additional PNGImg images.

**Changes from the previous build.** The 630 images and 34 remaining PNGImg inputs have 664 distinct RGBA hashes. RB8 saved 212,587 bytes across them. Of these archives, 449 shrank, 215 stayed the same size and none grew. Individual memory peaks can still increase. See [the balanced encode repeat](#balanced-cli-encoding-repeat) and [the PNGImg measurements](#pngimg-predictor-results).

**Textures.** RB8 e4 used 4.04% fewer bytes across 53 normal maps, with smaller archives on 11 individual maps. Across all 278 textures RB8 used 1.16% more bytes. The [texture breakdown](#texture-results-across-both-rgba8-panels) includes a comparison without the largest saving.

**PNGImg.** On the 126 PNGImg images within this set, the previous and current RB8 builds used 111,129,622 and 111,068,830 bytes. JPEG XL e7 used 108,167,308 bytes. The remaining gap is 2.68%. Across all 160 eligible PNGImg images, the [four-round repeat](#repeated-in-memory-decoding-on-all-160-pngimg-inputs) measured 4.1826 and 4.2697 seconds for warm in-memory decoding (+2.08%). See [the source breakdown](#pngimg-predictor-results) and [additional images](#remaining-pngimg-images-outside-the-630-image-comparison).

**Timed panel.** RB8 e4 used 729,151 fewer bytes than JPEG XL e7 across 130 images (1.13%). RB8 produced smaller archives on 30 images. Excluding the largest cutout, the RB8 total differs from JPEG XL e7 by -8,151 bytes on 129 images. JPEG XL e10 retained the smaller total on the 72 inputs with matching references. These measurements predate the 0.4.0 evaluation packages.

The four panels contain 130 distinct pixel hashes. The CLI tools run with four workers requested. All restored RGBA samples match their input, including color under zero alpha. The first four tables compare two development builds of RB8 at effort 4. Each timing is a sum of per-image medians over three alternating rounds. Memory is the highest process working set across all rounds. Negative changes in time, memory and size are improvements.

| RGBA8 panel | Images | Previous bytes | Current bytes | Smaller / same / larger |
|---|---:|---:|---:|---:|
| Cutouts | 12 | 23,830,713 | 23,827,221 | 10 / 2 / 0 |
| Transfer | 30 | 18,486,937 | 18,472,034 | 26 / 4 / 0 |
| Expanded | 60 | 13,206,267 | 13,194,953 | 36 / 24 / 0 |
| Validation | 28 | 8,094,964 | 8,087,185 | 22 / 6 / 0 |
| Total | 130 | 63,618,881 | 63,581,393 | 94 / 36 / 0 |

| Panel | Previous encode (s) | Current encode (s) | Previous PNG restore (s) | Current PNG restore (s) | Previous peak encode (MiB) | Current peak encode (MiB) |
|---|---:|---:|---:|---:|---:|---:|
| Cutouts | 2.444 | 2.459 | 1.141 | 1.032 | 119.82 | 107.72 |
| Transfer | 4.813 | 4.737 | 2.198 | 1.963 | 83.40 | 83.48 |
| Expanded | 4.209 | 4.203 | 2.669 | 2.158 | 33.44 | 35.00 |
| Validation | 2.479 | 2.487 | 1.428 | 1.173 | 35.44 | 35.66 |

| All RGBA8 inputs | Previous RB8 e4 | Development RB8 e4 | Change |
|---|---:|---:|---:|
| Archive bytes | 63,618,881 | 63,581,393 | -0.06% |
| Encode (s) | 13.945 | 13.886 | -0.42% |
| PNG restore (s) | 7.437 | 6.327 | -14.92% |
| Peak encoding working set (MiB) | 119.82 | 107.72 | -10.10% |
| Peak PNG restore working set (MiB) | 126.81 | 126.82 | +0.01% |

For each input, compare the largest working set across its three rounds. The median change was +100.0 KiB for encoding and +6.0 KiB for PNG restoration. Peak encoding memory increased by more than 2 MiB on 4 images. The largest increase was 3.24 MiB.

| In-memory RGBA8 decode | Images | Previous C ABI (s) | Current C ABI (s) | Change |
|---|---:|---:|---:|---:|
| Cutouts | 12 | 0.336 | 0.338 | +0.60% |
| Transfer | 30 | 0.718 | 0.727 | +1.28% |
| Expanded | 60 | 0.383 | 0.379 | -1.02% |
| Validation | 28 | 0.260 | 0.262 | +0.65% |
| Total | 130 | 1.697 | 1.706 | +0.53% |

C ABI runs decode to preallocated rows with eight padding bytes, using the default Rayon pool. After a warm-up, each round takes the median of nine calls on cutouts and seven on the other panels. These numbers compare RB8 builds only.


Across the 130 per-image medians, the current build was faster on 62 for in-memory decode, 127 for PNG restoration and 58 for encoding. CLI times include process startup and file I/O. Small timing differences may be noise.

### JPEG XL e10 size comparison

| Matched panel | Images | Previous RB8 e4 | Current RB8 e4 | JPEG XL e10 | Current gap |
|---|---:|---:|---:|---:|---:|
| Cutouts | 12 | 23,830,713 | 23,827,221 | 23,069,809 | +3.28% |
| Expanded | 60 | 13,206,267 | 13,194,953 | 12,168,642 | +8.43% |
| Total | 72 | 37,036,980 | 37,022,174 | 35,238,451 | +5.06% |

The JPEG XL e10 byte counts come from prior verified runs on matching pixel hashes. This comparison excludes the transfer and validation panels.

On the 72 inputs with matching JPEG XL e10 references, RB8 e4 goes from 37,036,980 to 37,022,174 bytes. JPEG XL e10 totals 35,238,451 bytes. The RB8 size gap changes from +5.10% to +5.06%. RB8 produces the smaller archive on 5 of these inputs.

The larger RB8 archives add 1,912,992 bytes. Smaller RB8 archives offset 129,269 bytes. The five largest shortfalls account for 38.9% of the excess.

| Largest size gaps against JPEG XL e10 | Extra RB8 bytes |
|---|---:|
| `pngimg/dog_PNG23603.png` | 409,826 |
| `pngimg/floral_frame_PNG53.png` | 103,510 |
| `pngimg/mailbox_PNG63.png` | 95,804 |
| `textures_plants/plant_18.png` | 70,560 |
| `pngimg/christmas_wreath_PNG1.png` | 64,981 |

### Paired JPEG XL e7 comparison

A separate single round alternates which codec runs first on each input. The CLI tools run sequentially with four workers requested. Times include startup and file I/O. All restored samples were checked, including RGB under transparent pixels.

| RGBA8 panel | Codec | Archive bytes | Encode (s) | PNG restore (s) | Peak encode (MiB) | Peak restore (MiB) |
|---|---|---:|---:|---:|---:|---:|
| Cutouts | RB8 e4 | 23,827,221 | 2.549 | 1.000 | 109.26 | 126.89 |
| Cutouts | JPEG XL e7 | 24,501,914 | 14.739 | 5.152 | 332.41 | 156.66 |
| Transfer | RB8 e4 | 18,472,034 | 4.970 | 1.959 | 83.37 | 66.48 |
| Transfer | JPEG XL e7 | 19,121,471 | 26.439 | 9.545 | 224.77 | 93.88 |
| Expanded | RB8 e4 | 13,194,953 | 4.649 | 2.214 | 33.46 | 13.58 |
| Expanded | JPEG XL e7 | 13,000,889 | 20.905 | 5.665 | 73.67 | 19.47 |
| Validation | RB8 e4 | 8,087,185 | 2.614 | 1.155 | 35.39 | 19.54 |
| Validation | JPEG XL e7 | 7,686,270 | 11.666 | 3.635 | 136.31 | 27.92 |
| Total | RB8 e4 | 63,581,393 | 14.783 | 6.328 | 109.26 | 126.89 |
| Total | JPEG XL e7 | 64,310,544 | 73.748 | 23.997 | 332.41 | 156.66 |

| CLI comparison | RB8 lower | Equal | JPEG XL e7 lower |
|---|---:|---:|---:|
| Archive size | 30 | 0 | 100 |
| Encode time | 130 | 0 | 0 |
| PNG restore time | 130 | 0 | 0 |
| Peak encode RAM | 130 | 0 | 0 |
| Peak PNG restore RAM | 130 | 0 | 0 |

The total size difference for RB8 relative to JPEG XL e7 is -1.13%. It produces smaller archives on 30 of 130 images. Excluding the largest JPEG XL e7 archive (`pngimg/pizza_PNG44037.png`), the remaining 129 images total 46,398,961 bytes for RB8 and 46,407,112 bytes for JPEG XL e7 (-0.02%). The following rows regroup the same inputs by source.

| Source | Images | RB8 e4 bytes | JPEG XL e7 bytes | RB8 minus JPEG XL |
|---|---:|---:|---:|---:|
| icon_512 | 20 | 700,942 | 600,163 | +100,779 |
| pngimg | 36 | 34,238,723 | 34,652,345 | -413,622 |
| screenshot_game | 14 | 4,981,751 | 4,993,605 | -11,854 |
| screenshot_web | 6 | 7,722,019 | 8,374,753 | -652,734 |
| textures_pk | 8 | 2,812,251 | 2,728,396 | +83,855 |
| textures_pk01 | 12 | 2,473,353 | 2,384,016 | +89,337 |
| textures_pk02 | 12 | 2,049,971 | 1,999,160 | +50,811 |
| textures_plants | 22 | 8,602,383 | 8,578,106 | +24,277 |

### Additional RGBA8 validation on 500 images

The two matching RB8 CLI and DLL pairs verified every RGBA byte on 500 additional QOI benchmark images. The test selected native RGBA8 PNGs by SHA-256 of the relative path in round-robin source order. It excluded all 130 development pixel hashes and duplicates within the new panel. Images from the same collection may depict related content. This corpus informed predictor development. It is not a blind test. The encoders ran concurrently, so this table reports sizes only. JPEG XL e7 used lossless encoding with invisible RGB retained. The validation runner checked the decoded samples against the same pixel hashes.

All inputs were re-encoded as metadata-free PNGs before testing. One original file, `Htdamg_affinity.png`, contained an invalid iCCP checksum. The loader read its original critical PNG chunks without ancillary metadata. These checks compare sample values only.

| Source | Images | Previous bytes | Current bytes | Change | Smaller / same / larger |
|---|---:|---:|---:|---:|---:|
| icon_512 | 90 | 2,928,908 | 2,908,343 | -0.70% | 49 / 41 / 0 |
| pngimg | 90 | 76,876,178 | 76,830,107 | -0.06% | 69 / 21 / 0 |
| screenshot_game | 89 | 26,193,135 | 26,163,570 | -0.11% | 55 / 34 / 0 |
| screenshot_web | 7 | 6,993,298 | 6,990,423 | -0.04% | 5 / 2 / 0 |
| textures_pk | 9 | 3,756,771 | 3,756,511 | -0.01% | 8 / 1 / 0 |
| textures_pk01 | 89 | 9,511,395 | 9,504,548 | -0.07% | 47 / 42 / 0 |
| textures_pk02 | 89 | 21,833,490 | 21,810,448 | -0.11% | 62 / 27 / 0 |
| textures_plants | 37 | 23,215,135 | 23,194,919 | -0.09% | 36 / 1 / 0 |
| Total | 500 | 171,308,310 | 171,158,869 | -0.09% | 331 / 169 / 0 |

Across all 630 images, the two RB8 builds total 234,927,191 and 234,740,262 bytes (-0.080%). The current build produced 425 smaller files, 205 equal sizes and 0 larger files.

### RGBA8 archive sizes against JPEG XL e7

Source rows cover the 500 additional images. The combined figure also includes the 130 timed inputs. Change compares total bytes. Median is the median of individual file size differences relative to JPEG XL e7. A win means RB8 produced a smaller file.

| Source | Images | RB8 e4 bytes | JPEG XL e7 bytes | Change | Median | Wins / ties / losses |
|---|---:|---:|---:|---:|---:|---:|
| icon_512 | 90 | 2,908,343 | 2,621,753 | +10.93% | +15.38% | 19 / 0 / 71 |
| pngimg | 90 | 76,830,107 | 73,514,963 | +4.51% | +5.88% | 12 / 0 / 78 |
| screenshot_game | 89 | 26,163,570 | 25,105,453 | +4.21% | +4.14% | 25 / 0 / 64 |
| screenshot_web | 7 | 6,990,423 | 7,023,902 | -0.48% | -2.14% | 4 / 0 / 3 |
| textures_pk | 9 | 3,756,511 | 3,704,297 | +1.41% | +1.78% | 2 / 0 / 7 |
| textures_pk01 | 89 | 9,504,548 | 8,904,806 | +6.74% | +6.54% | 1 / 0 / 88 |
| textures_pk02 | 89 | 21,810,448 | 21,856,308 | -0.21% | +4.03% | 15 / 0 / 74 |
| textures_plants | 37 | 23,194,919 | 23,201,872 | -0.03% | +1.66% | 16 / 0 / 21 |
| Additional | 500 | 171,158,869 | 165,933,354 | +3.15% | +5.49% | 94 / 0 / 406 |
| Timed | 130 | 63,581,393 | 64,310,544 | -1.13% | +4.46% | 30 / 0 / 100 |
| Combined | 630 | 234,740,262 | 230,243,898 | +1.95% | +5.29% | 124 / 0 / 506 |
| Excluding largest JPEG XL archive | 629 | 217,557,830 | 212,340,466 | +2.46% | +5.32% | 123 / 0 / 506 |

### PNGImg predictor results

The first two rows are disjoint. The remaining rows regroup those images. The twelve largest deficits are ranked by previous RB8 size minus JPEG XL e7 size. These inputs were available during development.

| PNGImg subset | Images | Previous RB8 | Current RB8 | Saved bytes | JPEG XL bytes | Current gap | RB8 wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| Original vs e7 | 36 | 34,253,444 | 34,238,723 | +14,721 | 34,652,345 | -1.19% | 6 |
| Additional vs e7 | 90 | 76,876,178 | 76,830,107 | +46,071 | 73,514,963 | +4.51% | 12 |
| All vs e7 | 126 | 111,129,622 | 111,068,830 | +60,792 | 108,167,308 | +2.68% | 18 |
| Twelve largest prior deficits vs e7 | 12 | 36,245,756 | 36,225,950 | +19,806 | 33,588,086 | +7.85% | 0 |
| Other additional images vs e7 | 78 | 40,630,422 | 40,604,157 | +26,265 | 39,926,877 | +1.70% | 12 |
| All except largest e7 file | 125 | 93,946,350 | 93,886,398 | +59,952 | 90,263,876 | +4.01% | 17 |
| Matched vs e10 | 24 | 26,660,698 | 26,652,130 | +8,568 | 25,561,473 | +4.27% | 0 |

The current encoder used regional maps on 15 of the 90 additional images. Their net saving against the previous build was 9,235 bytes. The separate timing run reproduced all 90 archive sizes, projection tags and regional map sizes.

Times below compare RB8 e4 builds. The original 36 use three alternating rounds. The additional 90 use a separate single alternating CLI round and three timed C ABI calls per build after warm-up. Times are summed per image. Peaks are the largest observed process working sets. The two panels have different timing protocols.

| PNGImg | Build | Encode (s) | Restore PNG (s) | Decode to memory (s) | Peak encode (MiB) | Peak restore (MiB) |
|---|---|---:|---:|---:|---:|---:|
| Original 36 | baseline | 4.771 | 2.440 | 0.617 | 119.82 | 126.81 |
| Original 36 | candidate | 4.828 | 2.188 | 0.629 | 107.72 | 126.82 |
| Additional 90 | baseline | 22.546 | 7.950 | 2.762 | 152.56 | 130.71 |
| Additional 90 | candidate | 21.808 | 7.188 | 2.825 | 135.75 | 130.59 |

On the additional 90 images, 7 inputs used over 2 MiB more peak memory during encoding. The largest per-image change in that direction was +6.44 MiB on `pngimg/gas_stove_PNG10.png`. Each input has a single observation per build in this panel.

The following rows isolate files that actually carry a regional map in the new build. Changes use the previous build on those same inputs. Positive values mean more time or memory. Peak changes compare the largest working sets in each group. Palette search can change along with prediction.

| PNGImg subset | Map | Images | Encode | PNG restore | In-memory decode | Peak encode (MiB) | Peak restore (MiB) |
|---|---|---:|---:|---:|---:|---:|---:|
| Original | Yes | 6 | +6.70% | -14.10% | +7.12% | +0.01 | +0.07 |
| Original | No | 30 | +0.46% | -9.80% | +1.55% | -12.10 | +0.01 |
| Additional | Yes | 15 | -7.81% | -10.27% | +7.15% | -16.81 | -0.12 |
| Additional | No | 75 | -1.93% | -9.40% | +0.54% | +0.16 | -0.05 |

| Largest PNGImg savings | Previous bytes | Current bytes | JPEG XL e7 | Saved bytes |
|---|---:|---:|---:|---:|
| `pngimg/chef_PNG71.png` | 1,171,522 | 1,160,428 | 765,681 | 11,094 |
| `pngimg/gym_equipment_PNG131.png` | 117,549 | 115,505 | 100,337 | 2,044 |
| `pngimg/dreamcatcher_PNG28.png` | 5,737,430 | 5,735,397 | 5,366,565 | 2,033 |
| `pngimg/lamp_PNG3700.png` | 2,419,396 | 2,417,873 | 2,352,528 | 1,523 |
| `pngimg/confetti_PNG86980.png` | 149,935 | 148,524 | 177,883 | 1,411 |
| `pngimg/libra_PNG23.png` | 86,917 | 85,545 | 77,339 | 1,372 |

### Repeated in-memory decoding on all 160 PNGImg inputs

This follow-up checks the single-round result above. The same cached archives were decoded in four rounds per build, alternating the order on every image and round. Each round discarded one warm-up call and took the median of three timed C ABI calls. The harness verified every output row and its padding after each batch. Times exclude disk I/O. The table sums per-image medians across rounds. The last column counts inputs with a lower median time in the current build.

| Selection | Images | Previous (s) | Current (s) | Change | Faster |
|---|---:|---:|---:|---:|---:|
| Original | 36 | 0.6050 | 0.6089 | +0.65% | 16 |
| Additional | 90 | 2.6957 | 2.7365 | +1.51% | 38 |
| Remaining | 34 | 0.8819 | 0.9243 | +4.81% | 14 |
| All | 160 | 4.1826 | 4.2697 | +2.08% | 68 |
| Identical archive SHA-256 | 38 | 0.0886 | 0.0889 | +0.27% | 19 |
| Additional with map | 15 | 0.6907 | 0.7130 | +3.23% | 6 |
| Additional without map | 75 | 2.0050 | 2.0235 | +0.92% | 32 |

### Remaining PNGImg images outside the 630-image comparison

We rechecked the remaining eligible native RGBA8 files in the same PNGImg collection. The runner excluded all 630 earlier pixel hashes and duplicates. It retained the same limit of 262,144 blocks of 8 × 8 pixels. Every codec restored all RGBA samples. Jobs could overlap, so these rows report only archive bytes. These images are separate from the other tables.

| Images | Previous RB8 | Current RB8 | JPEG XL e7 | Change vs previous | Gap vs e7 |
|---:|---:|---:|---:|---:|---:|
| 34 | 25,467,201 | 25,441,543 | 24,754,949 | -0.101% | +2.77% |

Against the previous build, 24 shrank, 10 stayed the same size and 0 grew. Current RB8 beat JPEG XL e7 on 3 of 34 images.

Across all 160 eligible PNGImg images, RB8 went from 136,596,823 to 136,510,373 bytes (-0.06%). JPEG XL e7 used 132,922,257 bytes, leaving RB8 at +2.70%. RB8 produced the smaller archive on 21 images. This source total overlaps the 630-image comparison and must be reported separately.

### Texture results across both RGBA8 panels

These images are part of the 630-image comparison. The first four groups are disjoint. The normal map rows use filename suffixes only for reporting. The encoder sees pixels and dimensions. These data informed development.

| Group | Images | Previous RB8 | Current RB8 | JPEG XL e7 | Saved bytes | Gap vs e7 | RB8 wins vs e7 | Tag 25 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| pk | 17 | 6,569,897 | 6,568,762 | 6,432,693 | +1,135 | +2.12% | 2 | 0 |
| pk01 | 101 | 11,985,676 | 11,977,901 | 11,288,822 | +7,775 | +6.10% | 2 | 1 |
| pk02 | 101 | 23,885,418 | 23,860,419 | 23,855,468 | +24,999 | +0.02% | 18 | 13 |
| plants | 59 | 31,825,884 | 31,797,302 | 31,779,978 | +28,582 | +0.05% | 25 | 0 |
| All textures | 278 | 74,266,875 | 74,204,384 | 73,356,961 | +62,491 | +1.16% | 47 | 14 |
| Normal maps (PK01) | 26 | 1,405,711 | 1,404,928 | 1,143,065 | +783 | +22.91% | 2 | 1 |
| Normal maps (PK02) | 27 | 6,803,121 | 6,787,466 | 7,393,885 | +15,655 | -8.20% | 9 | 13 |
| All normal maps | 53 | 8,208,832 | 8,192,394 | 8,536,950 | +16,438 | -4.04% | 11 | 14 |
| All textures except largest saving | 277 | 73,957,397 | 73,898,493 | 73,134,638 | +58,904 | +1.04% | 47 | 14 |

The largest saving was 3,587 bytes on textures_pk02/pk02_plates01b_N.png. Across all 630 images, 14 used the sphere predictor. The size change includes all encoder decisions, including palette selection.

### Regional map overhead and net savings

Map bytes include the length field and compressed mode map. Net savings compare complete archives on files carrying a map. Changes also include model selection and frequency table coding. The totals include all of these effects. The PNGImg row overlaps the other rows and includes 34 additional images.

| Group | Images | With map | Map bytes | Net bytes saved on mapped files | Smaller / equal / larger with map | Net savings without map |
|---|---:|---:|---:|---:|---:|---:|
| Timed | 130 | 15 | 12,659 | +7,032 | 15 / 0 / 0 | +30,456 |
| Additional | 500 | 51 | 81,240 | +28,435 | 49 / 2 / 0 | +121,006 |
| Combined | 630 | 66 | 93,899 | +35,467 | 64 / 2 / 0 | +151,462 |
| All PNGImg | 160 | 27 | 51,857 | +15,237 | 27 / 0 / 0 | +71,213 |

### Balanced CLI encoding repeat

Each build ran first twice and second twice per image. Timings sum per-image medians over four pairs. The runner checked that each build produced the same archive hash in all four rounds, then decoded and verified both final archives. This independent repeat leaves the three-round measurements above unchanged.

| Panel | Images | Previous (s) | Current (s) | Change |
|---|---:|---:|---:|---:|
| Cutouts | 12 | 2.5578 | 2.5428 | -0.58% |
| Transfer | 30 | 4.9414 | 4.8451 | -1.95% |
| Expanded | 60 | 4.3197 | 4.3470 | +0.63% |
| Validation | 28 | 2.5874 | 2.6138 | +1.02% |
| Total | 130 | 14.4063 | 14.3486 | -0.40% |

### Archive composition on the 12 cutouts

Table bytes count explicitly stored entropy tables. Channel totals exclude these tables and include any internal Zstandard headers. A change in model selection can affect both the table and its payload.

| Component | Previous bytes | Current bytes | Change |
|---|---:|---:|---:|
| Header and maps | 1,548 | 1,548 | +0 |
| Palette indices | 110,316 | 110,316 | +0 |
| Explicit frequency tables | 74,384 | 70,892 | -3,492 |
| Red | 7,582,608 | 7,582,608 | +0 |
| Green | 7,711,152 | 7,711,152 | +0 |
| Blue | 8,153,772 | 8,153,772 | +0 |
| Alpha | 196,933 | 196,933 | +0 |
| Total | 23,830,713 | 23,827,221 | -3,492 |

### Repeatability of the largest cutout memory peak

On `pngimg/pizza_PNG44037.png`, archive hashes were stable within each build and different across builds. Neither build used RGB projection. Six extra alternating rounds per build are reported separately. These values do not replace the observed maxima in the main tables.

| Peak working set (MiB) | Build | Min | Median | Max |
|---|---|---:|---:|---:|
| Encode | baseline | 118.35 | 119.33 | 119.91 |
| Encode | candidate | 105.28 | 105.34 | 106.43 |
| PNG restore | baseline | 126.69 | 126.72 | 126.89 |
| PNG restore | candidate | 126.68 | 126.82 | 126.85 |

| CLI median across six runs | Previous (s) | Current (s) | Change |
|---|---:|---:|---:|
| Encode | 0.8706 | 0.8628 | -0.90% |
| PNG restore | 0.4922 | 0.4904 | -0.37% |

### Repeatability of the largest additional PNGImg memory peak

On `pngimg/dreamcatcher_PNG28.png`, archive hashes were stable within each build and different across builds. Neither build used RGB projection. Six extra alternating rounds per build are reported separately. These values do not replace the observed maxima in the main tables.

| Peak working set (MiB) | Build | Min | Median | Max |
|---|---|---:|---:|---:|
| Encode | baseline | 149.39 | 153.48 | 157.82 |
| Encode | candidate | 135.72 | 135.76 | 135.78 |
| PNG restore | baseline | 130.56 | 130.69 | 131.02 |
| PNG restore | candidate | 130.55 | 130.60 | 131.99 |

| CLI median across six runs | Previous (s) | Current (s) | Change |
|---|---:|---:|---:|
| Encode | 1.4532 | 1.1950 | -17.76% |
| PNG restore | 0.5122 | 0.4921 | -3.92% |

### Interpreting the PNGImg results

On the 90 additional PNGImg images, repeated in-memory decoding took 2.6957 seconds with the previous build and 2.7365 seconds with the current build (+1.51%). Peak working sets for CLI restoration to PNG were 130.71 and 130.59 MiB. These are separate measurements. The C ABI repeat measures latency and makes no peak memory claim. Across the 126 PNGImg files in the main comparison the size change was -60,792 bytes. No archive grew across the 630 images.

### Memory use and spatial models

The CLI transfers the decoded RGBA buffer to the encoder. Once the encoder has packed the residuals and ruled out retries that need the source, it can release the buffer before entropy coding. The borrowed Rust and C interfaces leave caller-owned data intact. The vertical mask transform now processes whole bytes, including carries between bytes.

The encoder shares neighborhood calculations across more green and chroma models. On large screened planes above 2.5 million residuals it accumulates counts and recreates context bytes only for candidates that clear the size bounds. Competing spatial models use the same initial size bound. When both qualify, the encoder compares their final frames after table compression. It also tries a sparse representation of the selected frequency table. Codes for zero runs and a separate sequence of low bytes for large counts reduce table overhead. Only a strictly shorter table replaces the original layout. This guarantee applies to the table alone. The comparisons above measure complete files, including any change in model choice.

The RGBA8 corpus was used during model development. The 34 additional PNGImg images were examined previously. The size panels exclude metadata. In a separate XMP check on jam_PNG63.png, RB8 e4 produced 162,648 bytes and JPEG XL e10 produced 161,325 bytes. Both recovered the XMP payload.

**Compatibility.** Sparse frequency tables use bit 30 in the spatial table length. Older builds can reject these archives. Use the matching decoder for these experimental archives.

On the 12 cutouts, the development decoder restored all 12 previous archives. The previous decoder restored 2 of the 12 new archives. Both checks compare SHA-256 hashes of decoded RGBA samples.

## Earlier development comparison

| Panel | Images | Codec | Archive bytes | Encode (s) | PNG restore (s) | Peak encode (MiB) | Peak restore (MiB) |
|---|---:|---|---:|---:|---:|---:|---:|
| RGBA8 cutouts | 12 | RB8 e4, development | 23,827,221 | 2.459 | 1.032 | 107.72 | 126.82 |
| RGBA8 cutouts | 12 | JPEG XL e7 | 24,501,914 | 14.941 | 5.034 | 332.62 | 158.21 |
| RGBA8 cutouts | 12 | JPEG XL e10 | 23,069,809 | 1237.907 | 6.743 | 2484.16 | 274.23 |
| Gray16 depth | 5 | RB8 e4, development | 124,676 | 0.987 | 0.196 | 11.81 | 7.09 |
| Gray16 depth | 5 | JPEG XL e10 | 127,502 | 13.944 | 0.281 | 26.90 | 11.40 |
| RGB16 | 9 | RB8 e4, development | 118,952 | 0.292 | 0.237 | 6.38 | 6.04 |
| RGB16 | 9 | JPEG XL e10 | 119,612 | 5.433 | 0.245 | 7.17 | 5.72 |
| RGBA16 | 4 | RB8 e4, development | 24,781 | 0.296 | 0.102 | 10.55 | 6.14 |
| RGBA16 | 4 | JPEG XL e10 | 24,915 | 2.184 | 0.126 | 29.27 | 16.44 |
| RGBA16 TIFF transfer | 2 | RB8 e4, development | 16,523 | 0.268 | 0.043 | 8.88 | 6.11 |
| RGBA16 TIFF transfer | 2 | JPEG XL e10 | 16,549 | 0.569 | 0.060 | 7.07 | 5.70 |
| RGBA8 transfer | 30 | RB8 e4, development | 18,472,034 | 4.737 | 1.963 | 83.48 | 66.47 |

- **RGBA8 cutouts.** The paired builds total 23,830,713 and 23,827,221 bytes. The dog cutout now uses 4,176,141 bytes. The largest cutout measures 17,182,432 bytes. RB8 uses 674,693 fewer bytes than JPEG XL e7. JPEG XL e10 still uses 757,412 fewer bytes than RB8. Paired PNG restoration takes 1141.4 ms on the baseline and 1032.3 ms on the development build. The corresponding in-memory C ABI decode takes 335.5 and 337.5 ms. RGBA8 encoding takes 2.444 and 2.459 s. Peak encoding working set is 119.82 and 107.72 MiB.
- **Dog cutout.** JPEG XL e10 measures 3,766,315 bytes. The latest RB8 archive remains 409,826 bytes larger. In the three paired rounds, median encoding takes 450.7 and 480.5 ms, and median in-memory restoration takes 52.7 and 52.4 ms. Peak encoding working set is 56.67 and 55.42 MiB.
- **RGBA16 TIFF transfer.** The tiled fixture measures 3,497 bytes against JPEG XL e10 at 3,512 bytes. The strip fixture measures 13,026 against 13,037 bytes. The TIFF pair totals 16,523 bytes versus 16,549 for JPEG XL e10. The total in-memory C ABI decode takes 182 microseconds on the baseline and 204 microseconds on the development build.
- **Other panels.** The four-image RGBA16 panel totals 24,781 bytes versus 24,915 for JPEG XL e10. Gray16 totals 124,676 bytes versus 127,502 and restores to PNG in 196.2 ms versus 281.3 ms. The 30-file RGBA8 transfer panel saves 14,903 bytes and restores in 1.963 s versus 2.198 s on the paired baseline. The paired e7 table above also includes this panel.

Windows x64 on AMD Ryzen 7 250, with four workers requested per CLI. The C ABI runs inside the measurement process with the default Rayon pool. Its timings compare RB8 builds only. JPEG XL uses libjxl 0.13.0 (5a7da83) in lossless mode with invisible RGB preserved. Both codecs encode identical metadata-free PNGs. The TIFF fixtures are normalized to RGBA16 PNGs with pinned sample hashes. The harness verifies every restored sample, including invisible RGB and full 16-bit values.

Encode and PNG restoration times include process startup and file I/O. RB8 comparisons sum per-image medians from three alternating rounds. The RGBA16 panels rotate JPEG XL through those rounds. Other JPEG XL rows use separately measured references with matching input hashes. The RGBA8 e10 reference has one run per image. In-memory measurements use preallocated, padded output rows and sum per-image medians from three rounds of warm calls. RGB16 and RGBA16 peaks use the largest per-image median and other peaks are panel maxima.

## Expanded RGBA8 comparison

The 60 full-resolution RGBA8 images come from seven QOI benchmark groups. All pixel hashes are distinct from the original 42 images. The selection balances alpha coverage and resolution within each group. It includes 16 opaque images, 10 with binary transparency, 10 with at least 20% partially transparent pixels and 24 with a smaller fraction of partially transparent pixels. This panel informed model selection during development. The table reports archive bytes.

| Input group | Images | Previous RB8 e4 | Development RB8 e4 | JPEG XL e10 |
|---|---:|---:|---:|---:|
| icon_512 | 8 | 258,198 | 257,752 | 180,537 |
| pngimg | 12 | 2,829,985 | 2,824,909 | 2,491,664 |
| screenshot_game | 10 | 2,930,708 | 2,929,293 | 2,871,623 |
| textures_pk | 4 | 1,132,625 | 1,132,032 | 1,070,708 |
| textures_pk01 | 8 | 1,761,949 | 1,761,529 | 1,656,698 |
| textures_pk02 | 8 | 1,646,106 | 1,644,343 | 1,555,794 |
| textures_plants | 10 | 2,646,696 | 2,645,095 | 2,341,618 |
| **Total** | **60** | **13,206,267** | **13,194,953** | **12,168,642** |

The earlier averaged-prediction build totals 13,887,651 bytes. The previous build totals 13,206,267 bytes. The development build saves 11,314 bytes (0.09%) across 36 images. 24 images keep their previous sizes and 0 grow. Against JPEG XL e10, RB8 uses 1,026,311 more bytes in aggregate, with 5 smaller archives and 0 ties. The size gap falls by 1.09% compared with the previous build.

| Measurement | Previous RB8 e4 | Development RB8 e4 | JPEG XL e10 |
|---|---:|---:|---:|
| Encode (s) | 4.209 | 4.203 | 774.390 |
| PNG restore (s) | 2.669 | 2.158 | 8.088 |
| Peak encoding working set (MiB) | 33.44 | 35.00 | 243.36 |
| Peak PNG restore working set (MiB) | 13.55 | 13.53 | 33.75 |

RB8 in-memory decode totals 0.383 s on the previous build and 0.379 s on the development build. RB8 times sum per-image medians from three alternating rounds with four configured workers. JPEG XL e10 uses one lossless run per image, with four requested workers and invisible RGB retained. Both codecs receive metadata-free PNGs with the same sample hashes. Every output is compared against its input, including RGB beneath zero alpha. JPEG XL reference encodes ran in multiple batches, some concurrently. The CLI timings above are indicative and include CLI startup and file I/O. The RB8 in-memory results use the C ABI with its default worker count and seven timed calls per round.

### Additional 28-image validation

Four further inputs per group were previously selected by hashed filename. These 28 images share no pixel hashes with the development panels and use the same paired RB8 protocol. All four panels have been inspected during development.

| Measurement | Previous RB8 e4 | Development RB8 e4 |
|---|---:|---:|
| Archive bytes | 8,094,964 | 8,087,185 |
| Encode (s) | 2.479 | 2.487 |
| In-memory decode (s) | 0.260 | 0.262 |
| Peak encoding working set (MiB) | 35.44 | 35.66 |

Of the 28 archives, 22 shrink, 6 keep the same size and 0 grow.

[Evaluation binaries](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.5.0) · [Published 0.3.1 results, including RGB8](https://github.com/Nerwe/rb8-showcase/blob/v0.3.1/BENCHMARKS.md) · [Earlier measurements](BASELINE.md)
