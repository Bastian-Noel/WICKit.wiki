# How It Works

A plain-language tour of what WICKit does when you browse a folder.

## WIC: the plug-in system Windows already has

**WIC** (Windows Imaging Component) is the part of Windows that turns an image file into pixels. Photos, Paint, Office
and File Explorer all ask WIC "can you decode this file?". Decoders are small COM components registered in the registry.
WICKit's job is to be those extra decoders. It adds no new viewer: any WIC-based application understands the new
formats the moment WICKit's decoders are registered.

Each decoder tells WIC which files it recognises (a byte pattern at a given position, or just the extension when the
format has no reliable signature) and which pixel formats it can return (8-bit BGRA by default; 16-bit, half-float and
float for HDR and RAW).

## What Explorer calls

When a folder is displayed, Explorer asks Windows' own photo thumbnail provider for a thumbnail; that provider asks WIC;
WIC picks a decoder (WICKit's if its pattern matches and it ranks first) and calls it. WICKit therefore does **not**
write its own thumbnail handler for images: it reuses the Windows one. The decoder follows strict rules because Explorer
waits for it:

- `Initialize` reads **only the header**; decoding starts at the first `CopyPixels`.
- No UI, no network, no exception crossing the COM boundary.
- A 100-megapixel limit and bounded memory; a bad file fails cleanly.

## Fast thumbnails: do less work

Decoding a 45-megapixel RAW to draw a 256-pixel square is wasteful, so decoders take shortcuts where the format allows
(see the per-format columns in [Supported Formats](Supported-Formats)):

| Shortcut | How it works | Formats |
|---|---|---|
| **Embedded thumbnail** | Use the preview stored in the file. It is validated against the decoded main image: same aspect ratio (within 1 px), never larger than the main image, big enough for the requested size; otherwise the full image is decoded. A common fallback is the JPEG thumbnail of the EXIF IFD1 | RAW, PSD, KRA/ORA, EXR, AVIF/HEIC (`thmb`), BPG |
| **Fast reduction** | The decoder advertises `IWICBitmapSourceTransform`, so WIC can ask for a small image directly | WebP (native scaled decode), JPEG XL (DC image only), JPEG 2000 (resolution levels), RAW (half-size), SVG (rendered at the requested size) |

Not every format has a shortcut; AVIF/HEIC have no partial decode, so tiled images are only decoded tile by tile with
bounded memory, which is **not faster**.

## Metadata and property columns

EXIF, XMP and IPTC blocks are exposed by the decoders (read-only) and decoded by WIC's own readers. Windows' photo
property handler (already registered by Windows for each extension) then fills the Details tab: dimensions, bit depth,
camera, lens, date taken, exposure, ISO, focal length. WICKit does **not** write its own property handler; it
registers the property lists (Details, Preview pane, tooltip, Tiles) for each image extension, copied from those Microsoft
registers for JPEG XL. Windows Search indexing uses the same handler; this still has to be confirmed in manual tests.
`wickit props <file>` shows what the Windows property system reports for a file.

## Convert to PNG / JPEG

An opt-in context-menu entry **Convert to PNG** / **Convert to JPEG** (and `wickit convert`): decodes through WIC (so
through WICKit's decoders), encodes with Windows' own PNG and JPEG encoders, first frame only, never overwrites
(`name.png`, `name (2).png`…).

- 16-bit integer images are scaled to 8 bits; HDR images get the sRGB curve then clipping at 1.0 (no tone mapping).
- Alpha is kept in PNG, composited on white in JPEG. ICC profile kept for integer sources (not for linear HDR).
- JPEG to JPEG copies Exif/XMP/IPTC; other sources to JPEG copy the TIFF tree of WICKit's decoders. **PNG gets no Exif**
  (Windows' encoder does not accept it), only the ICC profile.
- EXIF orientation is applied to the pixels.
- Up to 15 files at once from the menu (a Windows limit). Its placement under Windows 11 ("Show more options") remains to
  be observed.

## Lossless rotate

Microsoft does not document what Explorer's *Rotate* uses, and WICKit's formats have no WIC encoder. So WICKit does not
pretend: `wickit rotate` only changes the EXIF **orientation value** (never the pixels) of TIFF-structured files (NEF,
ARW, DNG, PEF, SRW, 3FR, TIFF…), through a verified temporary copy and an atomic replace. It refuses, without touching
the file, JPEG XL, HEIF and CR3, RAF, CRW, ORF, RW2, and any file without an orientation entry. There is no context-menu
entry for it yet.

## Ghostscript runs out of process

EPS needs Ghostscript, an AGPL program that parses PostScript, a risky language. It never runs inside Explorer: a
separate `vector_worker.exe` launches it with `-dSAFER`, a 10-second limit, a memory cap and a Windows job object that
kills it on close. WICKit checks the version (10.03.1 or later). It is installed by you and never bundled. See
[Quality and Security](Quality-and-Security).

## Colour and HDR

ICC profiles are exposed to applications; HDR sources keep 16-bit or float output instead of being forced to 8 bits.
Where the library already applies the EXIF rotation (libheif, libjxl), the decoder reports orientation 1 so the image is
not rotated twice.

Next: [Architecture](Architecture) for the code structure, [Windows Integration](Windows-Integration) for exactly what
is written in the registry.
