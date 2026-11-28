# OpenCore Direct Flash macOS

A simplified macOS installation method using a pre-prepared DMG image.

This project is designed to help users create a bootable macOS installation USB without manually preparing the installation media from scratch.

## Features

- Pre-prepared DMG image
- Direct USB flashing using balenaEtcher
- No need to manually create the installer USB
- Replace the EFI folder with your compatible EFI configuration
- OpenCore boot support
- Simplified macOS installation process

## Download

Download the DMG image from the link below:

**[Download macOS DMG](https://drive.google.com/drive/folders/1Ul3gNmAsK8ObBcghIi0LW-gDhJlCHM7s?usp=drive_link)**

## Requirements

- USB drive, 16GB or larger recommended
- balenaEtcher
- Compatible PC hardware
- A working and compatible OpenCore EFI folder
- Basic understanding of BIOS settings and macOS installation

## Installation Guide

### Step 1: Download the DMG

Download the provided DMG image from the Google Drive link.

### Step 2: Flash the image

1. Open balenaEtcher.
2. Select the downloaded DMG image.
3. Select your USB drive.
4. Click Flash.

**Warning:** Flashing will erase all data on the selected USB drive.

### Step 3: Replace the EFI folder

Mount the USB EFI partition.

Replace the existing EFI files with your own compatible OpenCore EFI configuration.

Make sure your EFI configuration matches your hardware.

### Step 4: BIOS Settings

Depending on your hardware, configure:

- Disable Secure Boot
- Enable AHCI
- Disable Fast Boot
- Configure boot mode appropriately

BIOS settings vary depending on your motherboard.

### Step 5: Boot using OpenCore

Restart your PC and select the USB drive from the boot menu.

Boot through OpenCore and select the macOS installer.

### Step 6: Install macOS

Follow the macOS installation instructions.

Installation requirements and compatibility depend on your hardware and macOS version.

## Important Notes

- This image does not include a universal EFI configuration for all computers.
- Users must provide their own compatible EFI files.
- Always back up your data before installing macOS.
- Installation success depends on hardware compatibility.
- This project is provided for educational and personal use.

## Disclaimer

This project is not affiliated with Apple, OpenCore, or balenaEtcher.

Users are responsible for ensuring that they comply with Apple's software licensing terms and use compatible hardware.

Use at your own risk.

## Credits

- OpenCore
- balenaEtcher
- Apple macOS
