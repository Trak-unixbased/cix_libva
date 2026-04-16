# cix-libva — Native Build & Install Guide

This directory contains the libva release source, used to natively build and install the libva library required by cix-vaapi on aarch64 platforms.

## Quick Build & Install

```bash
cd libva

# Install build dependencies
sudo apt-get update
sudo apt-get build-dep libva2
sudo apt install -y meson ninja-build

# Build
dpkg-buildpackage -b -uc -us

# Install all generated packages
sudo dpkg -i debian12/cix-libva2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-glx2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-drm2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-wayland2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-x11-2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-dev_2.22.*_arm64.deb
```

## Step by Step

### 1. Install Build Dependencies

```bash
sudo apt-get update
sudo apt-get build-dep libva2      # pulls all libva build dependencies (libdrm-dev, etc.)
sudo apt install -y meson ninja-build   # meson build system
```

`apt-get build-dep` automatically installs all development libraries required by the libva2 source package.

### 2. Build

```bash
dpkg-buildpackage -b -uc -us
```

| Flag | Meaning |
|------|---------|
| `-b` | Build binary packages only (no source package) |
| `-uc` | Do not sign the changelog |
| `-us` | Do not sign the .dsc file |

Build output goes to the parent directory, producing the following deb packages:

```
cix-libva2_2.22.*_arm64.deb          # Core VAAPI library
cix-libva-drm2_2.22.*_arm64.deb      # DRM integration (vaGetDisplayDRM)
cix-libva-x11-2_2.22.*_arm64.deb     # X11 display integration
cix-libva-glx2_2.22.*_arm64.deb      # GLX/OpenGL interop
cix-libva-wayland2_2.22.*_arm64.deb  # Wayland display integration
cix-libva-dev_2.22.*_arm64.deb       # Development headers and pkg-config
```

### 3. Install

```bash
sudo dpkg -i debian12/cix-libva2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-glx2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-drm2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-wayland2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-x11-2_2.22.*_arm64.deb
sudo dpkg -i debian12/cix-libva-dev_2.22.*_arm64.deb
```

All packages use the `cix-` prefix to coexist with the system `libva2` packages without conflict.

Install location: `/usr/share/cix/lib/`

## Package Description

| Package | Contents |
|---------|----------|
| cix-libva2 | Core libva library (libva.so) |
| cix-libva-drm2 | DRM integration (vaGetDisplayDRM) |
| cix-libva-x11-2 | X11 display integration |
| cix-libva-glx2 | GLX/OpenGL interop |
| cix-libva-wayland2 | Wayland display integration |
| cix-libva-dev | Headers + .pc + cmake config |

## Verify Installation

```bash
# Check library files
ls -l /usr/share/cix/lib/libva*.so*

# Check pkg-config
export PKG_CONFIG_PATH=/usr/share/cix/lib/pkgconfig
pkg-config --modversion libva
pkg-config --libs libva
```

## Relationship with System libva2

| Item | System libva2 | cix-libva2 |
|------|---------------|------------|
| Source | Ubuntu/Debian repository | Built from this directory |
| Package name | libva2 | cix-libva2 |
| Coexistence | — | Coexists with system packages |
| Purpose | System default VAAPI library | Dedicated dependency for cix-vaapi |
