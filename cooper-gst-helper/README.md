# cooper-gst-helper

This page describes the optional helper library and sample applications for Cooper software development kit (SDK) GStreamer pipelines.
Builds `libamba_gst_helper.so`.

| Item | Value |
|------|-------|
| Version | 0.0.9 |
| License | LGPL-2.0-or-later |


## Related Projects

| Project | Relationship |
|---------|--------------|
| [cooper-gst-plugin](../cooper-gst-plugin/README.md) | Provides Cooper GStreamer elements at runtime |
| [cooper-gstd](../cooper-gstd/README.md) | GStreamer Daemon (GSTD) patches with `cam_control` |

## Prerequisites

Set `AMBACPU` and install all build dependencies with one `dnf install`;
refer to the [top-level README](../README.md).

## Platform

Set `AMBACPU` to match the user's device before building.

| Device | Command |
|--------|---------|
| **DevKit** | `export AMBACPU=n1_655` |

Every `make` line in this guide assumes this variable is already exported.
Use the same value to build and install.

Verify:

```bash
pkg-config --exists libamba-mcl-${AMBACPU} \
  && echo "AMBACPU=${AMBACPU} is correct"
```

## Get Source

The build system requires the repository root directory to be named
`amba_gst_helper`.  In the examples below, replace **`/WORK_path`** with the
absolute path to the user's working directory (for example, `/home/user/src`):

```bash
git clone https://github.com/Ambarella-Inc/cooper-gst-helper.git /WORK_path/amba_gst_helper
cd /WORK_path/amba_gst_helper && git checkout <tag>
```

## Build

Build the library first, then the unit tests.

```bash
# DevKit:  export AMBACPU=n1_655

cd /WORK_path/amba_gst_helper/source
make AMBACPU=${AMBACPU}

cd /WORK_path/amba_gst_helper/unit_test
make AMBACPU=${AMBACPU}
```

## Clean

```bash
cd /WORK_path/amba_gst_helper/source
make clean AMBACPU=${AMBACPU}

cd /WORK_path/amba_gst_helper/unit_test
make clean AMBACPU=${AMBACPU}
```

## Install

```bash
cd /WORK_path/amba_gst_helper/source
sudo make install INSTALL_DIR=/usr AMBACPU=${AMBACPU}

cd /WORK_path/amba_gst_helper/unit_test
sudo make install INSTALL_DIR=/usr AMBACPU=${AMBACPU}

sudo ldconfig
```

This installs:

- `/usr/lib64/libamba_gst_helper.so*`
- `/usr/include/ambarella/amba_gst_helper/`
- `/usr/bin/test-venccap-rtsp-loop-record`
- `/usr/bin/test-vod-rtsp`
- `/usr/bin/test-uri-dec-inference`

To install elsewhere, change `INSTALL_DIR` in both `source/` and `unit_test/`
(for example `/opt/amba`).  Run `ldconfig` only if the library directory is
on the system loader search path.

## Verify

```bash
ls /usr/lib64/libamba_gst_helper.so*
ls /usr/include/ambarella/amba_gst_helper/
ls /usr/bin/test-venccap-rtsp-loop-record \
   /usr/bin/test-vod-rtsp \
   /usr/bin/test-uri-dec-inference
```

## Sample applications

The unit-test binaries install to `/usr/bin/`.  Run `--help` on each for full
option lists.

### `test-vod-rtsp` (MP4 over RTSP)

**Video-on-demand (VOD) RTSP server:** replays one or more **local MP4 files** as
RTSP streams so you can exercise RTSP clients, decode pipelines, or overlay /
inference graphs **without live camera or encoder setup**. Each `--add` file can
use an auto or explicit RTSP mount point; container codecs can be auto-detected
or set manually (H.264 / H.265 / MJPEG, Opus / AAC).

```bash
test-vod-rtsp --help
# Example: one file, RTSP port 8554
test-vod-rtsp --add /path/to/video.mp4 -p 8554
```

With `-i`, the process accepts interactive commands (`help`, `list`, `quit`).
See `--help` for `--add` syntax (`FILE`, optional mount point, video/audio
format tags).

### `test-venccap-rtsp-loop-record` (encode + loop record + RTSP)

Streams from `amba_venccap2`, loop-records segmented MP4, and serves RTSP.
Requires board capture / encode to be configured (same Cooper GStreamer stack as
production pipelines). Defaults: RTSP `rtsp://127.0.0.1:8554/test`, loop files
under `/tmp/output_########.mp4`.

```bash
test-venccap-rtsp-loop-record --help
# Defaults (port 8554, mount /test, H.264 + Opus from alsasrc)
test-venccap-rtsp-loop-record
# Custom port and loop-record prefix
test-venccap-rtsp-loop-record -p 8554 -o /tmp/myclip --no-audio
```

Use `--help` for `-m` mount point, `-n` / `-t` loop limits, video stream ID, and
format options.

### `test-uri-dec-inference` (URI decode + NN inference)

Decodes RTSP, file, or other URIs through **nnstreamer** (`uridecodebin` →
inference). `--uri` (`-u`) and `--model` (`-m`) are required. Tensor I/O and
post-process type depend on the `.bin` (see `--help` and `test_nnctrl` on the
board).

```bash
test-uri-dec-inference --help
# Local MP4 + YOLOv5-style model (adjust -T / -P for your network)
test-uri-dec-inference -u file:///path/to/video.mp4 \
  -m /path/to/model.bin \
  -T "in_name:images,out_name:output" -P amba_yolov5
```

## Troubleshooting

| Symptom | Likely Cause |
|---------|----------------|
| `Package libamba-mcl-… was not found` | `AMBACPU` is incorrect in the user's device, or the SDK development packages are missing, refer to [top-level README](../README.md) |
| Build errors / wrong paths | Repository is not at `/WORK_path/amba_gst_helper` or `/WORK_path` is not an absolute path |

## License

LGPL-2.0-or-later; refer to the `LICENSE` / copyright headers in the source tree.
