# RB8 lossless image codec

RB8 compresses static raster images and restores every decoded pixel sample. The photographic mode is tuned for RGB8. The streaming mode handles 8- and 16-bit grayscale, RGB and alpha rasters with bounded codec workspace. Archives can also carry supported EXIF, ICC and XMP metadata.

## [Evaluation binaries](https://github.com/Nerwe/rb8-showcase/releases/tag/v0.3.1)

| Platform | Download | Contents |
|---|---|---|
| Windows x64 | [Windows binary package](https://github.com/Nerwe/rb8-showcase/releases/download/v0.3.1/rb8-windows-x64.zip) | CLI, viewer, DLL and import library |
| Linux x64 | [Linux binary package](https://github.com/Nerwe/rb8-showcase/releases/download/v0.3.1/rb8-linux-x64.zip) | Shared library |

The binaries come from RB8 revision `c4070cb`. Each archive includes the applicable [RB8 terms](LICENSE) and third-party notices. [SHA-256 checksums](https://github.com/Nerwe/rb8-showcase/releases/download/v0.3.1/SHA256SUMS.txt)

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

- **RGB8 photographs.** Use `-e 3` for the photographic setting in the release benchmarks.
- **RGBA8 and 16-bit images.** Use `-e 4` to enable the highest compression setting for these inputs. RB8 preserves all samples, including RGB under fully transparent pixels. Interlaced PNG and other supported formats may use an in-memory import path with a pixel limit.
- **Large rasters.** Use `--stream` for bounded-memory encoding of a non-interlaced PNG. The raw streaming commands also accept tightly packed interleaved samples.

A decoder from this release is required for archives that select one of the new compression modes. The current decoder reads existing RB8 archives.

## Benchmarks

The release comparison covers RGB8 photographs, RGBA8 cutouts, Gray16 depth maps, and RGB16 and RGBA16 images. The table includes archive size, encoding time, PNG restoration time and peak memory for both codecs. [Full comparison](BENCHMARKS.md)
