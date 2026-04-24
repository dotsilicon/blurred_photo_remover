# Blurred Photo Remover

Blurred Photo Remover scans folders and sub-folders, detects blurry images, and moves them into a separate `_Blurred` folder for quick cleanup.

## Download

Download the latest release from the GitHub Releases section.

## Features

- Scan a selected folder and all sub-folders
- Detect blurred images automatically
- Move detected blurred images into a `_Blurred` folder
- Preserve sub-folder structure inside `_Blurred`
- One-click **Start / Pause / Resume**
- **Stop** button to cancel scanning
- Compact desktop interface
- About and Terms of Use dialogs
- Supports common image formats and selected modern/camera formats

## Supported Image Formats

- JPG / JPEG / JFIF
- PNG
- WEBP
- TIFF / TIF
- HEIC / HEIF
- AVIF
- DNG
- Nikon RAW
- Canon RAW
- Sony RAW
- Olympus RAW
- Panasonic RAW
- Fujifilm RAW
- Pentax RAW
- Sigma RAW

## How It Works

1. Open the app
2. Click **Select Folder**
3. Choose the folder you want to scan
4. Click **Start**
5. The app checks images inside the selected folder and its sub-folders
6. Detected blurred images are moved into a `_Blurred` folder inside the selected root folder

## Folder Behavior

The app creates this folder automatically:

```text
_SelectedFolder/
└── _Blurred/
