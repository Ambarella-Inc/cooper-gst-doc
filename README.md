# Cooper GStreamer

The following are source packages for GStreamer-based multimedia pipelines on **DevKit**, and built on the Lychee operating system (OS) with the Cooper software development kit (SDK).
Each project below has its own build and usage notes; this page covers shared platform setup and dependencies.

## Projects

| Project | Role | Document |
|---------|------|----------|
| [cooper-gstd](https://github.com/Ambarella-Inc/cooper-gstd) | Board setup and pipeline control; GStreamer Daemon（GSTD）patches with `cam_control` | [README](cooper-gstd/README.md) |
| [cooper-gst-plugin](https://github.com/Ambarella-Inc/cooper-gst-plugin) | GStreamer plugin (`libgstamba.so`); elements for capture, encoding, inference, and compositing | [README](cooper-gst-plugin/README.md) |
| [cooper-gst-helper](https://github.com/Ambarella-Inc/cooper-gst-helper) | Optional helper library and sample apps | [README](cooper-gst-helper/README.md) |

## Cooper Foundry Version 3.0 and Branch

| Project | Branch | Head Digest |
|---------|--------|-------------|
| [cooper-gstd](https://github.com/Ambarella-Inc/cooper-gstd) | `cooper_foundry_3.0` folder | N/A |
| [cooper-gst-plugin](https://github.com/Ambarella-Inc/cooper-gst-plugin) | `1.6.1_cooper_foundry_3.0` | `<head>` |
| [cooper-gst-helper](https://github.com/Ambarella-Inc/cooper-gst-helper) | `0.0.9_cooper_foundry_3.0` | `<head>` |

## Platform: Set `AMBACPU` Before Every Build

Makefile-based projects pass **`AMBACPU`** to `make`; cooper-gstd passes it to the GSTD Meson builds.
It must match the platform suffix embedded in the Cooper SDK package and pkg-config names.

| Device | `AMBACPU` Value |
|--------|-----------------|
| **DevKit** | `n1_655` |

Export it once per shell session and reuse it in every build / install command:

```bash
# DevKit
export AMBACPU=n1_655
```

Users must confirm that the suffix matches what is installed on the user's board:

```bash
pkg-config --exists libamba-mcl-${AMBACPU} \
  && echo "AMBACPU=${AMBACPU} is correct"
```

If this fails, the user is either using the wrong `AMBACPU` for the device or the
matching Cooper SDK packages are not installed.

## Common requirements

- **Hardware:** DevKit
- **Operating system (OS):** Lychee OS
- **Clone directory:** Makefile-based projects must use a fixed root directory
  name (refer to each project README).  The **cooper-gstd** ships patches only; it also
  clones the upstream [gstd-1.x](https://github.com/RidgeRun/gstd-1.x) at the pinned
  commit,  documented in [cooper-gstd/README.md](cooper-gstd/README.md).

> **Note:** These components cannot be built on a generic Linux PC without the
> Cooper SDK development packages.

## Dependencies

Install all build dependencies once before building any of these projects below.
Set `AMBACPU` first (refer to the [Platform](#platform-set-ambacpu-before-every-build)),
then run:

```bash
sudo dnf install \
  gcc gcc-c++ make pkg-config meson ninja-build \
  gstreamer1-devel gstreamer1-plugins-base-devel gstreamer1-rtsp-server-devel \
  freetype-devel bzip2-devel zlib-devel libpng-devel \
  alsa-lib-devel glib2-devel cyclonedds-devel \
  json-glib-devel libsoup-devel libdaemon-devel jansson-devel libedit-devel \
  libuuid-devel \
  libamba-lwapputils-devel libamba-aac-devel libamba-textinsert-devel \
  libamba-sei-box-devel libamba-eazydds-devel \
  libamba-cavalry-mem-${AMBACPU}-devel \
  libamba-vproc-${AMBACPU}-devel \
  libamba-nnctrl-${AMBACPU}-devel \
  libamba-mcl-${AMBACPU}-devel \
  libamba-mcl-gen-${AMBACPU}-devel \
  libamba-iav-${AMBACPU}-devel \
  libamba-iav-cam-ctrl-${AMBACPU}-devel \
  libamba-efm-${AMBACPU}-devel \
  libamba-eazyai-${AMBACPU}-devel \
  libamba-arbitrary-blur-${AMBACPU}-devel \
  ambarella-cooper-${AMBACPU}-sdk-generic-header \
  ambarella-cooper-${AMBACPU}-cavalry-header
```

This single command covers **cooper-gst-plugin**, **cooper-gst-helper**, and
**cooper-gstd**.

## Check dependencies

Verify all required pkg-config modules after `export AMBACPU=…`:

```bash
for pc in \
  gstreamer-1.0 gstreamer-plugins-base-1.0 \
  gstreamer-rtsp-1.0 gstreamer-rtsp-server-1.0 \
  freetype2 bzip2 zlib libpng alsa glib-2.0 gio-unix-2.0 \
  CycloneDDS json-glib-1.0 libsoup-2.4 libdaemon jansson libedit uuid \
  libamba-lwapputils libamba-aacenc libamba-aacdec libamba-textinsert_v2 \
  libamba-sei-box libamba-eazydds \
  libamba-cavalry-mem-${AMBACPU} \
  libamba-vproc-${AMBACPU} \
  libamba-nnctrl-${AMBACPU} \
  libamba-mcl-${AMBACPU} \
  libamba-mcl-gen-${AMBACPU} \
  libamba-iav-${AMBACPU} \
  libamba-iav-cam-ctrl-${AMBACPU} \
  libamba-efm-${AMBACPU} \
  libamba-eazyai-postprocess-${AMBACPU} \
  libiav-blur-${AMBACPU} \
  ${AMBACPU}-cooper-sdk-generic-header \
  ${AMBACPU}-cavalry-header; do
  pkg-config --exists "$pc" && echo "OK  $pc" || echo "MISSING  $pc"
done
```

Every line should print `OK`.  If any module is `MISSING`, install the
corresponding development package (refer to the [Dependencies](#dependencies)) and
run the check again.

Run the following to browse available Cooper SDK pkg-config modules on the system:

```bash
pkg-config --list-all | grep -E 'libamba|cooper|CycloneDDS'
```
