# cooper-gstd

The following are patches for the [GStreamer Daemon (GSTD)](https://github.com/RidgeRun/gstd-1.x) on the
Cooper software development kit (SDK).  For general GSTD usage (`gstd`, `gst-client`, and pipeline lifecycle),
refer to the [upstream GSTD documentation](http://developer.ridgerun.com/wiki/index.php/GStreamer_Daemon).

> **Note:** This repository contains patches only and not the GSTD source code.
> Download the upstream GSTD tree at the pinned commit, apply these patches,
> then build with Meson.

This repository adds **cam_control** integration for Cooper SDK (`libamba-iav-cam-ctrl`,
`libamba-mcl-gen`, and `libamba-eazydds`).

| Item | Value |
|------|-------|
| Upstream | [RidgeRun/gstd-1.x](https://github.com/RidgeRun/gstd-1.x) |
| Documentation | [GStreamer Daemon wiki](http://developer.ridgerun.com/wiki/index.php/GStreamer_Daemon) |
| Upstream version | 0.15.2 |
| Upstream commit | `dac03d5e4102080a8f3ef274a6a6583455962095` |
| License | Upstream: GNU Library General Public License (LGPL) v2.1 or later, and BSD-3-Clause |

## Related Projects

| Project | Relationship |
|---------|--------------|
| [cooper-gst-plugin](../cooper-gst-plugin/README.md) | Independent, optional on the same system |
| [cooper-gst-helper](../cooper-gst-helper/README.md) | Independent, optional on the same system |

## Prerequisites

Set `AMBACPU` and install all build dependencies with one `dnf install`;
refer to the [top-level README](../README.md).

## Platform

Set `AMBACPU` to match the user's device before building.

| Device | Command |
|--------|---------|
| **DevKit** | `export AMBACPU=n1_655` |

Every build step below assumes this variable is already exported.

Verify:

```bash
pkg-config --exists libamba-iav-cam-ctrl-${AMBACPU} \
  && pkg-config --exists libamba-mcl-gen-${AMBACPU} \
  && echo "AMBACPU=${AMBACPU} is correct"
```

## Get source

In the examples below, replace **`/WORK_path`** with the absolute path to the user's
working directory (for example, `/home/user/src`).

### 1. Upstream GSTD (Pinned Commit)

```bash
git clone https://github.com/RidgeRun/gstd-1.x.git /WORK_path/gstd-1.x
cd /WORK_path/gstd-1.x
git checkout dac03d5e4102080a8f3ef274a6a6583455962095
```

Patches are tested against this commit only.  A different upstream revision may
fail to apply or build.

### 2. Patch Repository

```bash
git clone https://github.com/Ambarella-Inc/cooper-gstd.git /WORK_path/cooper-gstd
cd /WORK_path/cooper-gstd && git checkout <tag>
```

Expected layout:

```
/WORK_path/cooper-gstd/patches/
├── 0001-gstd-cam_control.patch
├── 0002-gstd-cam_control-support-dsp_v5.patch
├── 0003-gstd-cam_proc-via-dds.patch
├── 0004-gstd-cam_ctrl-dds-struct-update.patch
└── 0005-gstd-cam_control-callback-wait.patch
```

## Apply Patches

Run from the upstream source root (`/WORK_path/gstd-1.x`, where `meson.build`
lives):

```bash
cd /WORK_path/gstd-1.x

patch -p1 < /WORK_path/cooper-gstd/patches/0001-gstd-cam_control.patch
patch -p1 < /WORK_path/cooper-gstd/patches/0002-gstd-cam_control-support-dsp_v5.patch
patch -p1 < /WORK_path/cooper-gstd/patches/0003-gstd-cam_proc-via-dds.patch
patch -p1 < /WORK_path/cooper-gstd/patches/0004-gstd-cam_ctrl-dds-struct-update.patch
patch -p1 < /WORK_path/cooper-gstd/patches/0005-gstd-cam_control-callback-wait.patch
```

Apply **in order**, then set the MCL Lua runtime path:

```bash
sed -i 's|#define GSTD_MCL_GEN_LUA_PATH "/var/gstd_mcl_gen.lua"|\
#define GSTD_MCL_GEN_LUA_PATH "/run/gstd/gstd_mcl_gen.lua"|' \
    /WORK_path/gstd-1.x/libgstd/gstd_dds_manager.c
```

## Build

```bash
# DevKit:  export AMBACPU=n1_655

cd /WORK_path/gstd-1.x

gstd_cflags="-fPIC $(rpm --eval %optflags) $(pkg-config --cflags libamba-iav-cam-ctrl-${AMBACPU} libamba-mcl-gen-${AMBACPU}) \
  -DAMBA_DSP_ARCH_V6 -DEAZY_DDS_LIB=\\\"/usr/lib64/libamba-eazydds.so.1\\\""

gstd_ldflags="$(pkg-config --libs libamba-iav-cam-ctrl-${AMBACPU} libamba-mcl-gen-${AMBACPU})"

meson setup /WORK_path/gstd-1.x/build /WORK_path/gstd-1.x \
  --prefix=/usr \
  -Denable-tests=disabled \
  -Denable-examples=disabled \
  -Denable-gtk-doc=false \
  -Denable-systemd=disabled \
  -Denable-initd=disabled \
  -Denable-python=disabled \
  -Dwith-gstd-runstatedir=/var/run/gstd \
  -Dwith-gstd-logstatedir=/var/log/gstd \
  -Dwith-gstd-runstatedir-runtime=/var/run/gstd \
  -Dwith-gstd-logstatedir-runtime=/var/log/gstd \
  -Dc_args="${gstd_cflags}" \
  -Dc_link_args="${gstd_ldflags}"

ninja -C /WORK_path/gstd-1.x/build
```

## Clean

```bash
rm -rf /WORK_path/gstd-1.x/build
```

To reconfigure after changing patches or Meson options, remove the build
directory and run `meson setup` again.

## Install

```bash
sudo ninja -C /WORK_path/gstd-1.x/build install
sudo ldconfig

sudo mkdir -p /var/log/gstd /run/gstd
sudo chmod 1777 /run/gstd
```

This installs:

- `/usr/bin/gstd`
- `/usr/bin/gst-client`
- GSTD libraries under `/usr/lib64/`

To install elsewhere, change `--prefix=<path>` in **Build** and point the runtime
directories at the same prefix:

```bash
--prefix=<path> \
-Dwith-gstd-runstatedir=<path>/run/gstd \
-Dwith-gstd-logstatedir=<path>/log/gstd \
-Dwith-gstd-runstatedir-runtime=<path>/run/gstd \
-Dwith-gstd-logstatedir-runtime=<path>/log/gstd
```

Adjust `/usr/lib64` in the `EAZY_DDS_LIB` line if `libamba-eazydds.so.1` is not
under `/usr/lib64`.

## Verify

Connect the sensor required by the user's Lua configuration before loading it.

Start `gstd`, then load a board configuration with the `cam_control` extension
(absolute path required):

```bash
# Terminal 1
gstd

# Terminal 2
gst-client cam_control idle
gst-client cam_control load_lua /absolute/path/to/config_v3.lua
```

## Troubleshooting

| Symptom | Likely Cause |
|---------|----------------|
| `patch` rejects hunks | Upstream is not at commit `dac03d5e…` |
| Meson: `libamba-iav-cam-ctrl-…` not found | Wrong `AMBACPU` or SDK devel packages missing, refer to the [top-level README](../README.md) |
| Link errors for `libamba-mcl-gen` | `libamba-mcl-gen-${AMBACPU}-devel` not installed |
| `cam_control` command missing | Patches not applied or the build is incomplete |

## License

Patches in this repository are provided under the same license terms as the
upstream GSTD project.  Refer to upstream `COPYING` in `/WORK_path/gstd-1.x`.
