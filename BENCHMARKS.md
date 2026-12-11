# RB8 0.3 benchmark results

RB8 and libjxl 0.13.0 used the same inputs and a four-worker setting on Windows x64. The measurements were run on the release candidate before the version was set to 0.3.0. RB8 0.3.1 changes C ABI error reporting for invalid headers. It uses the same encoder as 0.3.0. Each restored PNG matched the source samples, including RGB under fully transparent pixels.

| Panel | Images | Codec | Archive bytes | Encode (s) | PNG restore (s) | Peak encode (MiB) | Peak restore (MiB) |
|---|---:|---|---:|---:|---:|---:|---:|
| RGB8 photographs | 4 | RB8 e3 | 4,811,230 | 20.517 | 1.097 | 214.44 | 14.51 |
| RGB8 photographs | 4 | JPEG XL e10 | 4,911,095 | 185.751 | 1.524 | 241.44 | 19.58 |
| RGBA8 cutouts | 12 | RB8 e4 | 25,624,006 | 6.490 | 2.065 | 205.64 | 137.14 |
| RGBA8 cutouts | 12 | JPEG XL e7 | 24,501,914 | 17.931 | 6.965 | 333.75 | 156.77 |
| Gray16 depth | 5 | RB8 e4 | 124,676 | 1.415 | 0.435 | 11.68 | 7.69 |
| Gray16 depth | 5 | JPEG XL e10 | 127,502 | 19.150 | 0.366 | 26.91 | 11.50 |
| RGB16 | 9 | RB8 e4 | 118,952 | 0.429 | 0.228 | 6.45 | 6.14 |
| RGB16 | 9 | JPEG XL e10 | 119,612 | 6.407 | 0.304 | 7.18 | 5.79 |
| RGBA16 | 4 | RB8 e4 | 28,517 | 0.316 | 0.116 | 10.29 | 6.19 |
| RGBA16 | 4 | JPEG XL e10 | 24,915 | 2.508 | 0.147 | 28.94 | 16.56 |

RGB8 and RGBA8 ran once per image. Gray16, RGB16 and RGBA16 used three alternating runs per image, and the table sums the per-image medians. Encode and restore times include CLI startup and PNG I/O. Encode and restore memory are process working sets. The table reports the largest peak per dataset for RGB8, RGBA8 and Gray16 and the largest per-image median peak for the 16-bit color panels.

On the RGB8, Gray16 and RGB16 control sets, the RB8 archives are smaller than those produced by JPEG XL e10. On the 12 RGBA8 cutouts, RB8 closes 52.21% of the original size gap to JPEG XL e7. JPEG XL produces smaller archives on the RGBA8 and RGBA16 sets, and restores Gray16 to PNG faster on this dataset.

[Evaluation binaries](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.3.1) · [Earlier measurements](BASELINE.md)
