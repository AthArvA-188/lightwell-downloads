# Lightwell for Windows

A photo editor with automatic corrections, alternate looks, object removal and fill, background editing, relighting, cropping, and export. All AI processing runs locally on your computer. No account, API key, or internet connection is needed after download.

[Download the latest Windows installer](https://github.com/AthArvA-188/lightwell-downloads/releases/latest)

## Install

Download `Lightwell-Setup-0.1.0.exe` from the release and run it. The installer includes the AI models and adds desktop and Start menu shortcuts. It requires 64-bit Windows 10 or 11. A compatible graphics card accelerates processing.

The installer is unsigned, so Windows may show a SmartScreen prompt. Verify that the file came from this repository before running it.

## Use

1. Open or drag in a photo. Lightwell applies an automatic correction.
2. Choose a version below the photo or adjust its light, colors, and background.
3. Brush over unwanted areas with Remove, then press Enter. Cycle through the available fills.
4. Use Export to save a JPEG, PNG, WebP, AVIF, or TIFF.

Use Ctrl+O to open, Ctrl+E to export, Ctrl+Z to undo, and Ctrl+Shift+Z to redo. Hold the backslash key to compare with the original.

## Current limits

- HEIC and camera RAW files are not supported; convert them first.
- Export does not preserve original EXIF metadata.
- Photos above 50 megapixels are reduced on open.
- Large filled regions may look softer than their surroundings. Fill reconstructs from nearby image content and does not generate arbitrary objects from text prompts.
- Enlargement is limited to outputs below 80 megapixels.

This repository hosts the Windows downloads and usage guide.
