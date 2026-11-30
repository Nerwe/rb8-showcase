# RB8 benchmark update

The tables report lossless reconstruction on distinct test sets. Timing and memory figures apply to the operation and build described under each table.

The Kodak24 and RGBA16 streaming runs used the development build from source revision `17893f0`.

## Kodak24 RGB8 end-to-end

| Codec | Archive bytes | Encode s | PNG restore s | Peak encode MiB | Peak restore MiB | Exact restores |
|---|---:|---:|---:|---:|---:|---:|
| RB8 model parallel | 9,911,497 | 72.775 | 2.447 | 67.20 | 9.18 | 24/24 |
| JPEG XL e7 | 10,131,884 | 21.584 | 3.120 | 39.25 | 16.02 | 24/24 |
| JPEG XL e10 | 9,955,353 | 400.215 | 3.253 | 73.21 | 15.70 | 24/24 |

RB8 produced 2.18% fewer bytes than JPEG XL e7 and 0.44% fewer than e10. Its archives were smaller on 24 and 17 of 24 photographs, respectively.

Windows x64 on an AMD Ryzen 7 250. RB8 used `--model --parallel` with four Rayon workers. JPEG XL used libjxl 0.13.0 in lossless mode with four workers. Both read identical metadata-free RGB8 PPM files and restored RGB8 PNGs. One run per image and codec in rotating order. Times sum the individual CLI runs and include process startup, I/O and the cost of writing the PNG output for restores. Each row reports the maximum process working set for each operation across the 24 images. Decoded PNG samples were compared byte for byte with the source RGB8 pixels outside the timers.

## RGBA8 archive size

| Dataset | Images | Source PNG bytes | RB8 v10 bytes | JPEG XL e7 bytes | Experimental RB8 bytes |
|---|---:|---:|---:|---:|---:|
| PNG cutouts | 8 | 3,337,716 | 4,739,135 | 2,033,798 | 2,726,723 |
| 512 px icons | 8 | 306,094 | 523,964 | 177,894 | 265,932 |
| Web screenshots | 8 | 21,619,731 | 25,711,074 | 10,780,714 | 13,188,609 |
| Plant textures | 8 | 4,568,609 | 6,783,930 | 2,650,159 | 3,929,695 |
| Total | 32 | 29,832,150 | 37,758,103 | 15,642,565 | 20,110,959 |

The 32 images are an independent panel of native RGBA8 files. RB8 v10 and libjxl 0.13.0 e7 encoded metadata-free PNGs generated from the same samples. JPEG XL used lossless mode with invisible RGB samples retained. The source PNG column shows the original files, which may carry metadata. All decoders preserved the complete RGBA raster.

The planar RGBA prototype uses 128-row bands and omits metadata and block checksums. Its archive total was 46.74% below RB8 v10 and 28.57% above JPEG XL e7. The prototype is a research executable with a separate format. Sizes were measured for all three encoders. Comparative encode and decode times for this panel are unavailable.

## Streaming v10

| Input | Raw bytes | Archive bytes | Encode s | Restore s | Peak encode MiB | Peak restore MiB |
|---|---:|---:|---:|---:|---:|---:|
| Synthetic RGBA16, 20,000 × 20,000 | 3,200,000,000 | 13,580,313 | 5.516 | 5.125 | 7.24 | 5.98 |

The v10 raw CLI round-tripped the periodic 3.2 GB raster with a matching SHA-256. Times include transfer through pipes and Python-side hashing. Peak working sets cover the encoder and decoder child processes individually. The data pattern is synthetic and repetitive, so archive size and processing times apply to this input only.

[Earlier JPEG XL efforts 1–11, metadata tests and deployment checks](BASELINE.md)
