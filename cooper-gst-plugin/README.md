# cooper-gst-plugin

This page describes the GStreamer plugin for Cooper software development kit (SDK) on the Lychee operating system (OS).  Builds `libgstamba.so` which
registers GStreamer elements for capture, encoding, inference, compositing, and related multimedia / machine learning（ML）processing.

| Item    | Value    |
| ------- | -------- |
| Version | 1.6.1    |
| License | GNU Library General Public License (LGPL) v2.0 |

## Related Projects

| Project                                             | Relationship                              |
| --------------------------------------------------- | ----------------------------------------- |
| [cooper-gst-helper](../cooper-gst-helper/README.md) | Uses Cooper GStreamer elements at runtime |
| [cooper-gstd](../cooper-gstd/README.md)             | GStreamer Daemon (GSTD) patches with `cam_control` |

## Supported Model Garden Networks

The table below lists supported Model Garden `models`  
that pair with `mlinference2` and the typed `mlpost_*` elements (validated on DevKit, `AMBACPU=n1_655`).

Paths are relative to a runtime `model_garden/` root (for example,
`model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin`). 

| Network | Task | Model Garden (N1-655) | Post-process element | `type` |
| ------- | ---- | ---------------------- | -------------------- | ------ |
| **DepthAnythingV2** | Monocular depth | `DepthAnythingV2/n1-655_depthanything_v2_small_act16.bin`, `DepthAnythingV2/n1-655_depthanything_v2_small_amba_optimized.bin` | `mlpost_seg` | `depthanythingv2` |
| **LongCLIP** (image encoder) | Image embedding / similarity | `LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin` | `mlpost_emb` | `clip_image` |
| **RetinaFace** | Face detection | `RetinaFace/n1-655_retinaface_resnet50_act16.bin`, `RetinaFace/n1-655_retinaface_resnet50_amba_optimized.bin` | `mlpost_det` | `retinaface` |
| **RTMDet** | Object detection | `RTMDet/n1-655_rtmdet_nano_act16.bin` | `mlpost_det` | `rtmdet` |
| **RTMPose** | Human pose | `RTMPose/n1-655_rtmpose_m_act16.bin`, `RTMPose/n1-655_rtmpose_m_amba_optimized.bin` | `mlpost_pose` | `rtmpose` |
| **YOLOP** | Detection + drivable-area segmentation | `YOLOP/n1-655_yolop_act16.bin`, `YOLOP/n1-655_yolop_amba_optimized.bin` | `mlpost_detseg` | `yolop` |
| **YOLOv8** | Object detection | `YOLOV8/n1-655_yolov8_s_det_act16.bin`, `YOLOV8/n1-655_yolov8_s_det_amba_optimized.bin` | `mlpost_det` | `yolov8_det` |
| **YOLOX** | Object detection | `YOLOX/n1-655_yolox_s_act16.bin`, `YOLOX/n1-655_yolox_s_amba_optimized.bin` | `mlpost_det` | `yolox` |

## Prerequisites

Set `AMBACPU` and install all build dependencies with one `dnf install`,
refer to the [top-level README](../README.md).

## Platform

Set `AMBACPU` to match the user's device before building:

| Device         | Command                 |
| -------------- | ----------------------- |
| **DevKit**    | `export AMBACPU=n1_655` |

Every `make` line in this guide assumes this variable is already exported.
Use the same value for build and install.

Verify:

```bash
pkg-config --exists libamba-mcl-${AMBACPU} \
  && echo "AMBACPU=${AMBACPU} is correct"
```

## Get source

The build system requires the repository root directory to be named
`amba_gst_plugins`.  In the examples below, replace **`/WORK_path`** with the
absolute path to the user's working directory (for example, `/home/user/src`):

```bash
git clone https://github.com/Ambarella-Inc/cooper-gst-plugin.git /WORK_path/amba_gst_plugins
cd /WORK_path/amba_gst_plugins && git checkout <tag>
```

## Build

```bash
# DevKit:  export AMBACPU=n1_655

cd /WORK_path/amba_gst_plugins/src
make AMBACPU=${AMBACPU}
```

## Clean

```bash
cd /WORK_path/amba_gst_plugins/src
make clean AMBACPU=${AMBACPU}
```

## Install

```bash
cd /WORK_path/amba_gst_plugins/src
sudo make install INSTALL_LIB_DIR=/usr/lib64 AMBACPU=${AMBACPU}
sudo ldconfig
```

This installs:

- `libgstamba.so` to `/usr/lib64/gstreamer-1.0/`
- `libgstamba_ml_postprocess.so*` (versioned shared library and soname
  symlinks) to `/usr/lib64/`

`libgstamba.so` links against `libgstamba_ml_postprocess`; both must be
installed.  Defaults are `INSTALL_GST_PLUGIN_DIR=$(INSTALL_LIB_DIR)/gstreamer-1.0`
and `INSTALL_MLPP_LIB_DIR=$(INSTALL_LIB_DIR)`.

To install elsewhere, change `INSTALL_LIB_DIR` (for example
`/opt/amba/lib64`), or set `INSTALL_GST_PLUGIN_DIR` /
`INSTALL_MLPP_LIB_DIR` separately.  If the plugin is not on the system
default GStreamer search path, set `GST_PLUGIN_PATH` to
`<INSTALL_GST_PLUGIN_DIR>` when running GStreamer.  If
`libgstamba_ml_postprocess` is not under a directory searched by the
dynamic loader, adjust `LD_LIBRARY_PATH` or run `ldconfig` for that
prefix.

## Verify

```bash
gst-inspect-1.0 amba
ls /usr/lib64/gstreamer-1.0/libgstamba.so
ls /usr/lib64/libgstamba_ml_postprocess.so*
```

If `gst-inspect-1.0 amba` finds nothing:

```bash
export GST_PLUGIN_PATH=/usr/lib64/gstreamer-1.0
gst-inspect-1.0 amba
```

## How to Run

Inference pipelines use Cooper GStreamer elements; primarily `mlinference2`
(for neural network (NN) inference), typed post-processors (`mlpost_det`,
`mlpost_seg`, `mlpost_cls`, `mlpost_pose`, `mlpost_emb`, `mlpost_detseg`), and
`amba_draw_data_gen` / `amba_overlay_draw` (on-screen overlays). The legacy
`mlpostprocess` element is removed on Cooper Foundry 3.0 (`1.6.1_cooper_foundry_3.0`).

### Prerequisites

1. Install and build this plugin (refer to the sections above).
2. Obtain Model Garden binaries and place them under a `model_garden/`

   directory reachable at runtime.  Detection model may expect a label file (for example, `gstreamer/in/coco_class_names.txt` for COCO-based detectors).
3. Initialize on the board:

```bash
sudo modprobe cavalry
sudo cavalry_load -f /lib/firmware/cavalry.bin -r
sudo modprobe max96712 id=0x0201 dts_addr=1 use_max20087=0
sudo modprobe os08a10_mipi_brg brg_id=0x3
test_aaa_service -a &
# One console
gstd
# Another console
gst-client cam_control load_lua /usr/share/ambarella/gst_scripts/lua/${AMBACPU}/${AMBACPU}_vin0_1_6_streams_v3.lua
```

Live-camera setup with Lua requires [cooper-gstd](../cooper-gstd/README.md) with `cam_control`; the Lua file path must be an absolute path.

### Stream Viewer via Real-Time Streaming Protocol (RTSP)

For live mode with overlay-stream domain, start one `test-launch-v3` tool to start the encode and RTSP server, and then attach a separate inference pipeline per `stream_id`.  Example RTSP endpoints from validation: `rtsp://127.0.0.1:8554/test0` … `test5` (YOLOX on stream 0, RTMPose on stream 2, DepthAnything on stream 4, and more).

```bash
# "-c" was used for setup the counts of pipelines in test-launch, default 1.
# "enc" property was used for setup encoding params.
test-launch-v3  -c 6 "( amba_venccap2 stream-id=0 enc=stream_id:0,stop:1,canvas-id:0,type:h264,stream-output:0.0.1920.1080,start:1 ! queue ! h264parse ! rtph264pay name=pay0 pt=96 )" \
"( amba_venccap2 stream-id=1 enc=stream_id:1,stop:1,canvas-id:1,type:h264,stream-output:0.0.1920.1080,start:1 ! queue ! h264parse ! rtph264pay name=pay0 pt=96 )" \
"( amba_venccap2 stream-id=2 enc=stream_id:2,stop:1,canvas-id:2,type:h264,stream-output:0.0.720.480,start:1 ! queue ! h264parse ! rtph264pay name=pay0 pt=96 )" \
"( amba_venccap2 stream-id=3 enc=stream_id:3,stop:1,canvas-id:3,type:h264,stream-output:0.0.720.480,start:1 ! queue ! h264parse ! rtph264pay name=pay0 pt=96 )" \
"( amba_venccap2 stream-id=4 enc=stream_id:4,stop:1,canvas-id:4,type:h264,stream-output:0.0.720.480,start:1 ! queue ! h264parse ! rtph264pay name=pay0 pt=96 )" \
"( amba_venccap2 stream-id=5 enc=stream_id:5,stop:1,canvas-id:5,type:h264,stream-output:0.0.720.480,start:1 ! queue ! h264parse ! rtph264pay name=pay0 pt=96 )"

# Multiple VideoLAN Client (VLC) players can be opened in this way.
vlc --no-qt-video-autoresize --width=320 --height=240 rtsp://127.0.0.1:8554/test0 &
vlc --no-qt-video-autoresize --width=320 --height=240 rtsp://127.0.0.1:8554/test1 &
vlc --no-qt-video-autoresize --width=320 --height=240 rtsp://127.0.0.1:8554/test2 &
vlc --no-qt-video-autoresize --width=320 --height=240 rtsp://127.0.0.1:8554/test3 &
vlc --no-qt-video-autoresize --width=320 --height=240 rtsp://127.0.0.1:8554/test4 &
vlc --no-qt-video-autoresize --width=320 --height=240 rtsp://127.0.0.1:8554/test5 &

```

### Verify Model Information

`test_nnctrl_mfd` and `test_nnctrl` can help verify whether the model is working properly and print the  
`in_name` / `out_name` (and shapes) needed for `mlinference2`. On Cooper Foundry 3.0,
**run** `test_nnctrl_mfd` **first** — it matches the default inference path (`use_mfd=true`
on `mlinference2`).

If `test_nnctrl_mfd` fails with **PPV3 / MFD-related errors** (see [Known Issues](#known-issues)),
use the same `-b` … `--dummy` invocation with **`test_nnctrl`** instead. For that
model, add **`use_mfd=false`** on `mlinference2` in the GStreamer pipeline (`use-mfd=false`
on the `gst-launch-1.0` command line).

```bash
# Preferred: MFD path (default mlinference2)
test_nnctrl_mfd -b model_garden/YOLOX/n1-655_yolox_s_act16.bin --dummy
test_nnctrl_mfd -b model_garden/YOLOV8/n1-655_yolov8_s_det_act16.bin --dummy
test_nnctrl_mfd -b model_garden/YOLOP/n1-655_yolop_amba_optimized.bin --dummy

# Fallback after PPV3 / MFD errors
test_nnctrl -b model_garden/YOLOX/n1-655_yolox_s_act16.bin --dummy
# If test_nnctrl works well, use use_mfd=false on mlinference2 for this model
... ! mlinference2 use_mfd=false ...
```

Each Model Garden binary may use different `in_name` / `out_name` strings and input
resolutions. Copy the printed names into `mlinference2` in the pipelines below.

### Create GStreamer Pipeline for ML Process

The `gst-launch-1.0` tool builds pipelines as a linked list of elements separated
by `!`.

| Post-process element | Use for | `type` examples (see table above) |
| -------------------- | ------- | --------------------------------- |
| `mlpost_det` | Object / face detection | `yolox`, `yolov8_det`, `rtmdet`, `retinaface` |
| `mlpost_seg` | Segmentation / depth | `depthanythingv2` |
| `mlpost_pose` | Pose keypoints | `rtmpose` |
| `mlpost_emb` | Embeddings / similarity | `clip_image` |
| `mlpost_detseg` | Detection + segmentation | `yolop` |

Common properties:

- `mlinference2`: `in_name`, `out_name` (join multiple outputs with `+`), `model`,
  optional `use_mfd=false` when MFD load fails.
- `mlpost_*`: `type`, `coord_res` (`WxH` of the video canvas for box / pose /
  depth mapping), optional `label`, `conf_threshold`, `nms`, `top_k` on
  `mlpost_det` / `mlpost_detseg`.
- `amba_overlay_draw`: `stream_id` (matches encoded stream / canvas),
  `sync_pts`, `osd_offset`, `osd_size` (for 1920×1080 dual-buffer overlay,
  `4163584` is a typical value).

```bash
gst-launch-1.0 [ELEMENTTYPE] [PROPERTY=...] ! [ELEMENTTYPE] [PROPERTY=...] ...

# Live capture (preview buffer), it's required to set up canvas preview buffer ID.
amba_camsrc2 buf-id=0 ! ...

# Live capture (pyramid), it's required to set up canvas pyramid layer ID and channel ID.
amba_camsrc2 capture_type=pyramid ch_id=0 pyramid_layer=0 ! ...

# NN preprocess (NV12 from camsrc); for other formats use videoscale/videoconvert. It's required to set up `width`, `height` and `format` in the following caps.
... ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! ...

... ! videoscale ! videoconvert ! \
video/x-raw,format=RGBP,width=224,height=224 ! ...

# Inference + post-process + bbox overlay (YOLOX amba_optimized example)
... ! mlinference2 in_name=input out_name=model_output \
      model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! queue ! \
    mlpost_det type=yolox label=gstreamer/in/coco_class_names.txt \
      coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
    amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
    amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584
```

If inference cannot keep up with sensor frame rate, set `sync_pts=0` on
`amba_overlay_draw` to reduce IAV frame sync pressure. Use  
`GST_DEBUG="GST_TRACER:7" GST_TRACERS="framerate" gst-launch-1.0 ...` to measure element frame rates.

Example pipelines below follow the **Supported Model Garden Networks** table
(case-insensitive name order). Adjust `coord_res`, `stream_id`, and `buf-id` to
match the Lua / RTSP layout.

### DepthAnythingV2 — Live Camera with Depth on Overlay

After loading the Lua configuration and starting the RTSP server, run the pipeline
below (example: `stream_id=2`, `buf-id=2`, 720×480 depth ROI). Adjust
`coord_res` on `mlpost_seg` and ROI on `amba_draw_data_gen` together. View the depth on the stream overlay in VLC. 

```bash
# *_depthanything_v2_small_amba_optimized.bin (full ROI)
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=image out_name=depth \
    model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_amba_optimized.bin ! queue ! \
  mlpost_seg type=depthanythingv2 coord_res=720x480 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:depth" ! \
  amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=753664

# *_depthanything_v2_small_act16.bin (full ROI)
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=image out_name=depth \
    model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_act16.bin ! queue ! \
  mlpost_seg type=depthanythingv2 coord_res=720x480 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:depth" ! \
  amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=753664

# Show with half resolution (360×240 ROI; set osd_size to match)
# *_depthanything_v2_small_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=image out_name=depth \
    model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_amba_optimized.bin ! queue ! \
  mlpost_seg type=depthanythingv2 coord_res=360x240 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.360.240;type:depth" ! queue ! \
  amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=200704

# *_depthanything_v2_small_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=image out_name=depth \
    model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_act16.bin ! queue ! \
  mlpost_seg type=depthanythingv2 coord_res=360x240 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.360.240;type:depth" ! queue ! \
  amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=200704
```

### LongCLIP — Reference Embedding and Similarity

Only the LongCLIP **image encoder** is used in GStreamer (`mlpost_emb type=clip_image`).
Replace `/path/to/ILSVRC2012/` with a local image directory.

```bash
# 1. Generate reference embeddings (cat and dog examples)
gst-launch-1.0 filesrc location=/path/to/ILSVRC2012/val_0005.JPEG ! jpegdec ! videoconvert ! \
  video/x-raw,format=NV12 ! aspectratiocrop aspect-ratio=1/1 ! videoscale ! videoconvert ! \
  video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
  mlinference2 in_name=images out_name=image_features \
    model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
  mlpost_emb type=clip_image ! filesink location=/tmp/ref_cat.bin

gst-launch-1.0 filesrc location=/path/to/ILSVRC2012/val_0020.JPEG ! jpegdec ! videoconvert ! \
  video/x-raw,format=NV12 ! aspectratiocrop aspect-ratio=1/1 ! videoscale ! videoconvert ! \
  video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
  mlinference2 in_name=images out_name=image_features \
    model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
  mlpost_emb type=clip_image ! filesink location=/tmp/ref_dog.bin

# 2. Gallery similarity — cosine score vs reference (GST_DEBUG=mlpost_emb:4)
GST_DEBUG=mlpost_emb:4 gst-launch-1.0 multifilesrc location=/path/to/ILSVRC2012/val_%04d.JPEG ! \
  jpegdec ! videoconvert ! video/x-raw,format=NV12 ! aspectratiocrop aspect-ratio=1/1 ! \
  videoscale ! videoconvert ! video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
  mlinference2 in_name=images out_name=image_features \
    model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
  mlpost_emb type=clip_image reference-embedding=/tmp/ref_cat.bin ! fakesink sync=false

GST_DEBUG=mlpost_emb:4 gst-launch-1.0 multifilesrc location=/path/to/ILSVRC2012/val_%04d.JPEG ! \
  jpegdec ! videoconvert ! video/x-raw,format=NV12 ! aspectratiocrop aspect-ratio=1/1 ! \
  videoscale ! videoconvert ! video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
  mlinference2 in_name=images out_name=image_features \
    model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
  mlpost_emb type=clip_image reference-embedding=/tmp/ref_dog.bin ! fakesink sync=false
```

With `reference-embedding` set, `mlpost_emb` logs the cosine similarity between each
gallery frame and the reference vector.

### RetinaFace — Live Camera with bbox / Face Points on Overlay

After loading the Lua configuration and starting the RTSP server, run the GStreamer pipeline below.  View the detected bboxes and face points on the stream overlay in VLC.

```bash
# *_retinaface_resnet50_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=input out_name=box+conf+face_point \
    model=model_garden/RetinaFace/n1-655_retinaface_resnet50_amba_optimized.bin ! queue ! \
  mlpost_det type=retinaface label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=0 osd_offset=0 osd_size=4163584

# *_retinaface_resnet50_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=input out_name=box+conf+face_point \
    model=model_garden/RetinaFace/n1-655_retinaface_resnet50_act16.bin ! queue ! \
  mlpost_det type=retinaface label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=0 osd_offset=0 osd_size=4163584
```

### RTMDet — Live Camera with Person Detection (bbox)

RTMDet-nano is trained for **person** detection (often paired with RTMPose).
Input size 320×320; set `use_mfd=false` if MFD load fails.  
After loading the Lua configuration and starting the RTSP server, run the Gstreamer pipeline below.  View the detected bboxes on the stream overlay in VLC.

```bash
# n1-655_rtmdet_nano_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=320,height=320 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=images \
    out_name=output_stride8+output_stride16+output_stride32 \
    model=model_garden/RTMDet/n1-655_rtmdet_nano_act16.bin ! queue ! \
  mlpost_det type=rtmdet coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584
```

### RTMPose — Live Camera with Pose Estimation on Overlay

After loading the Lua configuration and starting the RTSP server, run the Gstreamer pipeline below.  View the pose estimation on the stream overlay in VLC.

```bash
# *_rtmpose_m_amba_optimized.bin (stream_id / buf-id 2, 720×480 canvas example)
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=192,height=256 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=input out_name=simcc_y+simcc_x \
    model=model_garden/RTMPose/n1-655_rtmpose_m_amba_optimized.bin ! queue ! \
  mlpost_pose type=rtmpose coord_res=720x480 conf_threshold=0.3 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:pose" ! \
  amba_overlay_draw stream_id=2 sync_pts=1 osd_offset=0 osd_size=753664

# *_rtmpose_m_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=192,height=256 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 use_mfd=false in_name=input out_name=simcc_y+simcc_x \
    model=model_garden/RTMPose/n1-655_rtmpose_m_act16.bin ! queue ! \
  mlpost_pose type=rtmpose coord_res=720x480 conf_threshold=0.3 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:pose" ! \
  amba_overlay_draw stream_id=2 sync_pts=1 osd_offset=0 osd_size=753664
```

### YOLOP — File Mode (Detection + Segmentation)

YOLOP fuses **object detection** and **drive-area / lane-line segmentation** in
`mlpost_detseg type=yolop`. Use **file mode** with a `tee` and `compositor`: one branch
shows the decoded video, the other runs ML at **640×384** RGBP and draws overlays
with `amba_draw_data_gen output-mode=video`.

Replace `/path/to/input_1080p.mp4` and `/path/to/output_yolop.mp4` with your source
and output paths. Confirm `in_name` / `out_name` with `test_nnctrl_mfd` (or
`test_nnctrl` and `use_mfd=false` on `mlinference2` if MFD / PPV3 fails; see
[Verify Model Information](#verify-model-information)). 

```bash
# n1-655_yolop_amba_optimized.bin — MP4 in, composited H.264 MP4 out
gst-launch-1.0 -e \
  filesrc location=/path/to/input_1080p.mp4 ! \
  qtdemux ! h264parse ! avdec_h264 ! queue ! \
  videoconvert ! videoscale ! \
    video/x-raw,format=ARGB,width=1920,height=1080,pixel-aspect-ratio=1/1 ! \
  tee name=t \
  t. ! queue ! comp.sink_0 \
  t. ! queue ! videoscale ! \
    video/x-raw,format=ARGB,width=640,height=384 ! queue ! \
  videoconvert ! video/x-raw,format=RGBP,width=640,height=384 ! queue ! \
  mlinference2 use_mfd=false \
    model=model_garden/YOLOP/n1-655_yolop_amba_optimized.bin \
    in_name=images out_name=det_out_s+drive_area_seg+lane_line_seg+det_out_m+det_out_l ! queue ! \
  mlpost_detseg type=yolop coord_res=1920x1080 conf_threshold=0.4 nms=0.3 top_k=100 ! queue ! \
  amba_draw_data_gen output-mode=video coord_res=1920x1080 \
    osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox" ! comp.sink_1 \
  compositor name=comp \
    sink_0::zorder=1 sink_0::xpos=0 sink_0::ypos=0 sink_0::width=1920 sink_0::height=1080 \
    sink_1::zorder=2 sink_1::xpos=0 sink_1::ypos=0 sink_1::width=1920 sink_1::height=1080 ! \
  videoconvert ! video/x-raw,format=I420,width=1920,height=1080 ! \
  openh264enc bitrate=4000000 ! h264parse ! mp4mux ! \
  filesink location=/path/to/output_yolop.mp4
```

### YOLOv8 — Live Camera with bbox on Overlay

Input 640×640. Confirm `in_name` / `out_name` with `test_nnctrl_mfd` (or  
`test_nnctrl` and `use_mfd=false` on `mlinference2` if MFD / PPV3 fails; see  
[Verify Model Information](#verify-model-information)). 

After loading the Lua configuration and starting the RTSP server, run the Gstreamer pipeline below.  View the detected bboxes on the stream overlay in VLC.

```bash
# *_yolov8_s_det_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=images out_name=output0_postproc \
    model=model_garden/YOLOV8/n1-655_yolov8_s_det_amba_optimized.bin ! queue ! \
  mlpost_det type=yolov8_det label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# *_yolov8_s_det_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=images out_name=output0_postproc \
    model=model_garden/YOLOV8/n1-655_yolov8_s_det_act16.bin ! queue ! \
  mlpost_det type=yolov8_det label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584
```

### YOLOX — Live Camera with bbox on Overlay

The pipeline flow is as follows:

1. Capture YUV from the canvas preview / pyramid buffer.

2. Preprocess to 640x640 RGBP.

3. Run NN inference (load and run the model).

4. Postprocess to obtain detection results with bbox information.

5. Generate drawn data from the NN results.

6. Draw boxes on the stream overlay (hardware).

Zero-copy from `amba_videoscale` / `amba_img_cvt` into `mlinference2` is enabled
by default when formats align; see the pipeline log.

```bash
# Preview buffer — *_yolox_s_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=input out_name=model_output \
    model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! queue ! \
  mlpost_det type=yolox label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# Preview buffer — *_yolox_s_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=images out_name=output \
    model=model_garden/YOLOX/n1-655_yolox_s_act16.bin ! queue ! \
  mlpost_det type=yolox label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# Pyramid buffer — *_yolox_s_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 capture_type=pyramid ch_id=0 pyramid_layer=0 ! \
  amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=input out_name=model_output \
    model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! queue ! \
  mlpost_det type=yolox label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# Pyramid buffer — *_yolox_s_act16.bin
gst-launch-1.0 amba_camsrc2 capture_type=pyramid ch_id=0 pyramid_layer=0 ! \
  amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=images out_name=output \
    model=model_garden/YOLOX/n1-655_yolox_s_act16.bin ! queue ! \
  mlpost_det type=yolox label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584
```

## Troubleshooting

| Symptom                               | Likely Cause                                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `Package libamba-mcl-… was not found` | Wrong `AMBACPU` for the user's device, or SDK devel packages missing; refer to the [top-level README](../README.md) |
| Build errors / wrong paths            | Repository is not at `/WORK_path/amba_gst_plugins`, or `/WORK_path` is not an absolute path           |
| `gst-inspect-1.0 amba` empty          | Plugin not on `GST_PLUGIN_PATH`; run `ldconfig` after install                                         |

## Known Issues

- On Cooper Foundry 3.0, **nnctrl MFD does not support PPV3** yet. If `test_nnctrl_mfd` or
  inference fails with MFD / PPV3-related errors, use `test_nnctrl` to print IO names and
  add `use_mfd=false` on `mlinference2` in the pipeline for that model (see
  [Verify Model Information](#verify-model-information)).
- When loading a Lua configuration with `cam_control`, the Lychee desktop may go black and
  recover automatically within about one minute.

## License

LGPL v2.0; refer to the `LICENSE` / copyright headers in the source tree.