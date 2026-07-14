# cooper-gst-helper

This page describes the optional helper library and sample applications for Cooper software development kit (SDK) GStreamer pipelines.
Builds `libamba_gst_helper.so`.

| Item | Value |
|------|-------|
| License | Apache License 2.0 |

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

## Troubleshooting

| Symptom | Likely Cause |
|---------|----------------|
| `Package libamba-mcl-… was not found` | `AMBACPU` is incorrect in the user's device, or the SDK development packages are missing, refer to [top-level README](../README.md) |
| Build errors / wrong paths | Repository is not at `/WORK_path/amba_gst_helper` or `/WORK_path` is not an absolute path |

## License

Apache License 2.0; refer to the `LICENSE` / copyright headers in the source tree.
