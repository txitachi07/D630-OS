# D630 OS

A lightweight, dark-themed Debian live system project aimed at older 64-bit PCs, including the Dell Latitude D630c.

## Current target
- Debian 13 (Trixie), amd64
- XFCE desktop with LightDM
- Legacy BIOS/MBR boot support
- Nouveau open-source graphics driver; no legacy proprietary NVIDIA driver is bundled
- NetworkManager, Firefox ESR, basic desktop utilities
- Conservative package selection for low-memory systems

## Build an ISO
The GitHub Actions workflow in `.github/workflows/build-iso.yml` builds the live ISO on GitHub-hosted Linux runners. Open **Actions**, select **Build D630 OS ISO**, and run the workflow. The resulting ISO is uploaded as a workflow artifact.

You can also build on a Debian 13 amd64 machine with `live-build` installed:

```bash
lb config
sudo lb build
```

## Important hardware notes
The NVIDIA Quadro NVS 135M is an old GPU. D630 OS uses Nouveau by default. Basic display support is the goal; modern 3D gaming performance is not promised. Confirm the exact GPU, Wi-Fi chipset, and BIOS settings on the target laptop before making hardware-specific changes.

## Safety
Test the ISO in a virtual machine or from USB first. Do not install to or format the laptop's internal drive until the live desktop, display, keyboard, touchpad, Wi-Fi, and audio have been checked. Back up important files before any installation.

## Project status
Early build scaffold. The ISO must be built and tested on real hardware before calling it a working release.
