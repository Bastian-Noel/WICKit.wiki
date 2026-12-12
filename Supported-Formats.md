# Supported Formats

WICKit supports **36 image formats (65 extensions)** in seven modules, counted from
[`formats.toml`](https://github.com/Bastian-Noel/WICKit/blob/main/formats.toml), the single source of truth. Video
(13 more formats, 22 extensions, in the `video` and `video_pro` modules) is **planned, not written yet**.

**What every image format gets:** decoding through WIC, so File Explorer thumbnails and the Details pane, and opening in
Photos, Paint, Office and any WIC-based application. Explorer thumbnails still need broader validation on real machines
([Project Status](Project-Status)).

The other columns say what the decoder does beyond that:

- **Metadata**: EXIF / XMP / IPTC (or the format's own fields) exposed to Windows.
- **Fast reduction**: the decoder can produce a small image without decoding the whole file (`IWICBitmapSourceTransform`).
- **Embedded thumbnail**: a preview stored in the file is used when it is valid and large enough (checked against the
  main image), otherwise the full image is decoded.

✅ yes · ➖ not applicable or none in the format · ❌ not done

## Legacy (`img_legacy`, written in-tree)

| Format | Extensions | Metadata | Fast reduction | Embedded thumb. | Notes |
|---|---|---|---|---|---|
| Truevision TGA | `.tga .icb .vda .vst` | ✅ TGA 2.0 extension area | ➖ | ➖ | Rare palette/type combinations may not be offered to WICKit by WIC |
| ZSoft PCX | `.pcx` | ➖ | ➖ | ➖ | |
| X PixMap | `.xpm` | ➖ | ➖ | ➖ | Only 14 basic X11 colour names recognised, others fail rather than show a wrong colour |
| PBM / PGM / PPM / PAM | `.pbm .pgm .ppm .pnm .pam` | ➖ | ➖ | ➖ | 8 and 16 bits; PAM with alpha |

## Web (`img_web`)

| Format | Extensions | Metadata | Fast reduction | Embedded thumb. | Notes |
|---|---|---|---|---|---|
| WebP | `.webp` | ✅ EXIF/XMP | ✅ native scaled decoding | ➖ | Lossy, lossless, alpha, animation (as frames), ICC |
| JPEG XL | `.jxl` | ✅ | ✅ DC image only (≥ 8× smaller) | ➖ | Up to float, animation, orientation, ICC |
| FLIF | `.flif` | ➖ (readable only after full decode) | ❌ | ➖ | **Off by default** (abandoned format) |

## HEIF family (`img_heif`)

| Format | Extensions | Metadata | Fast reduction | Embedded thumb. | Notes |
|---|---|---|---|---|---|
| AVIF | `.avif` | ✅ EXIF/XMP | Tiled images are decoded tile by tile (bounded memory, **not faster**); single-image files use the `thmb` thumbnail if big enough | ✅ `thmb` | 8–12 bit |
| HEIC / HEIF | `.heic .hif .heif` | ✅ | same as AVIF | ✅ `thmb` | **Need an HEVC decoder**, see below |
| BPG | `.bpg` | ✅ | ➖ | ✅ | **Needs an HEVC decoder**, see below |

## Camera RAW (`img_raw`, LibRaw)

| Format | Extensions | Notes |
|---|---|---|
| Canon | `.cr2 .cr3 .crw` | |
| Nikon | `.nef .nrw` | |
| Sony | `.arw .srf .sr2` | |
| Olympus | `.orf` | |
| Fujifilm | `.raf` | |
| Adobe DNG | `.dng` | Left to Windows' built-in DNG decoder where it exists |
| Panasonic / Leica | `.rw2 .rwl` | |
| Pentax | `.pef` | |
| Sigma / Foveon | `.x3f` | **Off by default** |
| Other | `.srw .3fr .mef .mos .erf .kdc .dcr .iiq` | Samsung, Hasselblad, Mamiya, Leaf, Epson, Kodak, Phase One |

For all RAW: ✅ embedded JPEG preview (falling back to the EXIF IFD1 thumbnail), ✅ half-size fast reduction, ✅ EXIF for
TIFF-based RAW and for CR3 and RAF; CRW, MRW and X3F metadata are not read. Full development to 8-bit sRGB. On a machine
where Microsoft's Raw Image Extension or the DNG decoder already claim an extension, **nothing is ticked by default**.

## Professional (`img_pro`)

| Format | Extensions | Metadata | Fast reduction | Embedded thumb. | Notes |
|---|---|---|---|---|---|
| OpenEXR | `.exr` | ✅ | ➖ full decode | ✅ `preview` attribute | Half/float. Deep, multi-part and multi-view images are not supported |
| JPEG 2000 | `.jp2 .jpf .jpx .j2k .j2c .jpc .jhc` | ✅ | ✅ resolution levels | ➖ | 8/16 bit, sYCC |
| DPX | `.dpx` | ✅ header strings | ➖ | ➖ | Raw code values (log to linear conversion not done) |
| Radiance HDR | `.hdr .rgbe .pic` | ➖ | ➖ | ➖ | Float, both RLE variants, XYZE |

## Layers (`img_layers`, composite image only)

| Format | Extensions | Metadata | Embedded thumb. | Notes |
|---|---|---|---|---|
| Photoshop | `.psd .psb` | ✅ | ✅ | 8/16/32 bit composite. Not supported: CMYK, Lab, multichannel, duotone, ZIP data, files saved without "Maximize compatibility" |
| GIMP XCF | `.xcf` | ✅ | ➖ | Composite of the common layer modes only (partial support per the roadmap) |
| Krita | `.kra` | ➖ | ✅ `preview.png` | Merged image, zip-bomb bounds |
| OpenRaster | `.ora` | ➖ | ✅ thumbnail | Merged image |

## Vector (`img_vector`)

| Format | Extensions | Notes |
|---|---|---|
| SVG | `.svg .svgz` | Rendered at the requested size (resvg), largest side ≤ 4096, external resources never read, still images only |
| Adobe Illustrator | `.ai` | PDF-compatible files, page 1 (PDFium); AI-PostScript files go through Ghostscript |
| EPS | `.eps .epsf .epsi` | **Needs Ghostscript** 10.03.1+ installed by you; runs out of process |

## Off by default, and why

| Format | Why |
|---|---|
| FLIF | The format and its library are abandoned (two defects in libflif were fixed by patch) |
| Sigma X3F | Off by default in `formats.toml` |
| Anything Windows already decodes | Not ticked unless you force it: WICKit never replaces what Windows handles well. Which extensions that covers depends on your machine (Store extensions, built-in decoders) |

The **Formats** page of the app shows which decoder WIC actually uses for each extension.

## What needs something extra

| Needs | For | Details |
|---|---|---|
| **An HEVC decoder** | `.heic .hif .heif` and `.bpg` | HEVC is patent-encumbered. The public package ships **no software HEVC decoder**: these formats are not ticked nor registered without one. The plan is to use the HEVC decoder Windows can install from the Microsoft Store; that path is **not finished**. A software-HEVC build (`full` preset) exists to compile yourself, at your own risk |
| **Ghostscript** 10.03.1+ | `.eps` (and AI-PostScript) | Installed separately, never bundled (AGPL) |
| PDFium (shipped) | `.ai` | Included in the package |

## Planned, not written

- **Video** thumbnails and properties (FLV, RealMedia, VOB, IFO, Ogg, VVC, Matroska, WebM, QuickTime/ProRes, 3GP, AVI…).
- **Blackmagic RAW** (`.braw`) and **RED** (`.r3d`): proprietary SDKs you would download yourself.
- Not planned: AFPHOTO (closed format).

See [Roadmap](Roadmap).
