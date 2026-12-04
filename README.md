# Folio PDF Studio

A complete PDF editor for Windows that works **offline** — edit, annotate, sign, convert and protect PDF files.
No subscription, no account, no tracking.

Get it from the Microsoft Store: *(link coming soon)*

## Features
- **Viewer:** tabs, thumbnails, bookmarks, fast search, zoom, dark mode, printing, remembers where you left off
- **Annotate:** highlighter in any color, underline, strikethrough, notes, text boxes, shapes, pen, stamps, comments panel
- **Edit:** edit existing paragraphs (font, size, bold, italic, color), add text and images, fill forms
- **Sign:** draw / type / import your signature; certificate-based digital signatures (PAdES) and verification
- **Pages:** merge, split, reorder, rotate, crop, insert, extract, page numbers, headers & footers, Bates numbers, watermarks
- **Convert:** OCR for scanned pages (English), PDF to Word (.docx), PDF to text/images, images to PDF, compress
- **Protect:** AES-256 passwords and permissions, true redaction, remove hidden information
- **Compare:** see what changed between two versions of a document

## Build from source (Windows 10/11, 64-bit)
1. Install Python 3.12 and run: `py -3.12 -m venv .venv` then `.venv\Scripts\pip install -r requirements.txt`
2. `build_exe.bat` → `dist\Folio PDF Studio\Folio PDF Studio.exe` (and a portable single-file .exe)
3. Optional: `build_installer.bat` (needs Inno Setup 6) → setup .exe; `build_store.bat` → Microsoft Store MSIX package
   (needs the `Microsoft.Windows.SDK.BuildTools` package unpacked into `tools\winsdk\pkg`)

Run from source for development: `run_dev.bat`.

## Project layout
| Path | What it is |
|---|---|
| `main.py` | Entry point |
| `pdfeditor/` | Application code (viewer, tools, dialogs, OCR, signing, security, conversion) |
| `tessdata/` | English OCR data (Tesseract, Apache 2.0) |
| `installer/` | Inno Setup script and third-party notices |
| `store/` | Microsoft Store listing, privacy policy, screenshots, submission guide |
| `tools/` | Build helpers (icons, version info, MSIX, screenshots, source zip) |
| `hooks/` | PyInstaller hooks that keep the build small |

## License
Copyright (C) 2026 the Folio PDF Studio authors.

Folio PDF Studio is free software: you can redistribute it and/or modify it under the terms of the
**GNU Affero General Public License version 3** (see [LICENSE](LICENSE)). It is distributed WITHOUT ANY WARRANTY.
It uses PyMuPDF/MuPDF (AGPL-3.0), Qt for Python (LGPL-3.0), Tesseract (Apache 2.0), pyHanko (MIT) and others —
see [installer/THIRD-PARTY-NOTICES.txt](installer/THIRD-PARTY-NOTICES.txt).
