# cooper-gst-plugin

This page describes the GStreamer plugin for Cooper software development kit (SDK) on the Lychee operating system (OS).  Builds `libgstamba.so` which
registers GStreamer elements for capture, encoding, inference, compositing, and related multimedia / machine learning（ML）processing.

| Item    | Value    |
| ------- | -------- |
| Version | 1.6.0    |
| License | GNU Library General Public License (LGPL) v2.0 |


## Related Projects

| Project                                             | Relationship                              |
| --------------------------------------------------- | ----------------------------------------- |
| [cooper-gst-helper](../cooper-gst-helper/README.md) | Uses Cooper GStreamer elements at runtime |
| [cooper-gstd](../cooper-gstd/README.md)             | GStreamer Daemon (GSTD) patches with `cam_control` |


## Supported Model Garden Networks

The **Model Garden** networks below are supported via `mlinference2` and
`mlpostprocess` (validated on DevKit, `AMBACPU=n1_655`).


| Network                      | Task                         | Model Garden                                                                                                                  | `mlpostprocess type` |
| ---------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| **YOLOX**                    | Object detection             | `YOLOX/n1-655_yolox_s_act16.bin`, `YOLOX/n1-655_yolox_s_amba_optimized.bin`                                                   | `yolox`              |
| **RTMPose**                  | Human pose                   | `RTMPose/n1-655_rtmpose_m_act16.bin`, `RTMPose/n1-655_rtmpose_m_amba_optimized.bin`                                           | `rtmpose`            |
| **RetinaFace**               | Face detection               | `RetinaFace/n1-655_retinaface_resnet50_act16.bin`, `RetinaFace/n1-655_retinaface_resnet50_amba_optimized.bin`                 | `retinaface`         |
| **DepthAnythingV2**          | Monocular depth              | `DepthAnythingV2/n1-655_depthanything_v2_small_act16.bin`, `DepthAnythingV2/n1-655_depthanything_v2_small_amba_optimized.bin` | `depthanythingv2`    |
| **LongCLIP** (image encoder) | Image embedding / similarity | `LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin`                                                               | `clip_image`         |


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

This installs `libgstamba.so` to `/usr/lib64/gstreamer-1.0/`.

To install elsewhere, change `INSTALL_LIB_DIR` (for example
`/opt/amba/lib64`).  If not installing to the system default path, set
`GST_PLUGIN_PATH` to `<INSTALL_LIB_DIR>/gstreamer-1.0` when running
GStreamer.

## Verify

```bash
gst-inspect-1.0 amba
ls /usr/lib64/gstreamer-1.0/libgstamba.so
```

If `gst-inspect-1.0 amba` finds nothing:

```bash
export GST_PLUGIN_PATH=/usr/lib64/gstreamer-1.0
gst-inspect-1.0 amba
```

## How to Run

Inference pipelines use Cooper GStreamer elements; primarily `mlinference2`
(for neural network (NN) inference), `mlpostprocess` (decode model outputs), and
`amba_draw_data_gen` / `amba_overlay_draw` (on-screen overlays).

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
gst-client cam_control load_lua /usr/share/ambarella/gst_lua/${AMBACPU}/${AMBACPU}_vin0_1_6_streams_v3.lua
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
$ vlc --no-qt-video-autoresize --width=320 --height=240   rtsp://127.0.0.1:8554/test0 &
$ vlc --no-qt-video-autoresize --width=320 --height=240   rtsp://127.0.0.1:8554/test1 &
$ vlc --no-qt-video-autoresize --width=320 --height=240   rtsp://127.0.0.1:8554/test2 &
$ vlc --no-qt-video-autoresize --width=320 --height=240   rtsp://127.0.0.1:8554/test3 &
$ vlc --no-qt-video-autoresize --width=320 --height=240   rtsp://127.0.0.1:8554/test4 &
$ vlc --no-qt-video-autoresize --width=320 --height=240   rtsp://127.0.0.1:8554/test5 &

```

### Verify Model Information

`test_nnctrl` / `test_nnctrl_mfd` can help verify whether the model is working properly and print the network information required for creating a GStreamer pipeline.

```bash
test_nnctrl -b model_garden/YOLOX/n1-655_yolox_s_act16.bin --dummy
```

Different model binary may have different in / out names and resolutions.

### Create GStreamer Pipeline for ML Process

The `gst-launch-1.0` command tool is used to build and run basic GStreamer pipelines.

Pipeline is a linked list of elements separated by exclamation marks `!`.

```bash
gst-launch-1.0 [ELEMENTTYPE] [PROPERTY=...] ! [ELEMENTTYPE] [PROPERTY=...] ...
```

The following shows some common elements used for ML process.

```bash
# For amba_camsrc2 element, it's required to set up canvas preview buffer ID or pyramid layer ID and channel ID.  Usually it is used for quering YUV in live mode.
gst-launch-1.0 amba_camsrc2 buf-id=0 ! ...
gst-launch-1.0 amba_camsrc2 capture_type=pyramid ch_id=0 pyramid_layer=0 ! ...

# For amba_videoscale/amba_img_cvt elements (NN preprocess), it's required to set up `width`, `height` and `format` in the following caps.  Since only for input with NV12 format, use GSteamer official elements videoscale / videoconvert instead for another input format.
... ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
amba_img_cvt ! video/x-raw,format=RGBP ! ...

... ! videoscale ! videoconvert ! \
video/x-raw,format=RGBP,width=224,height=224 ! ...

# For mlinference2 element (NN inference), it's require to set up `in_name` `out_name` and `model`.
# Multiple input / output names are supported by adding `+` between names.
# `use_mfd` means whether to use mfd application programming interfaces (APIs) to load / run the model, the default is true.
... ! mlinference2 in_name=input out_name=model_output \ model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! ...

# For mlpostprocess element (NN postprocess), it's require to set up `type` and `coord_res`.
# `type` means the type of the network.
# `coord_res` means the resolution (width x height) of the video to map the NN result coordinates.
# So the NN result coordinates are integer values but not normalized values.
# `label` means the path of the label file if needed.
... ! mlpostprocess type=yolox label=gstreamer/in/coco_class_names.txt \
coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! ...

# For amba_overlay_draw element, it's require to set up `stream_id`, `sync_pts`, `osd_offset`, and `osd_size`.
# `stream_id` means the stream ID of the video to draw the overlay, notice the relation with canvas ID.
# `osd_offset` means the offset of the overlay area address.
# `osd_size` means the size of the overlay area.
# For example, osd_size = clut_size(default 16x1024) + area_size(1920x1080) * buf_num(2)
# `sync_pts` means synchronizing overlay updates with DSP PTS.
... ! amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584 ! ...

# Note that users should not set up sync_pts=1 when the performance of test model was too low and can lead to IAV frame sync issue.
# For example, when the current stream frames per second (fps) is 30, if the fps of elements in the pipeline cannot reach 30, the frame sync issue will happen.
# Use GST_DEBUG="GST_TRACER:7" GST_TRACERS="proctime;framerate" to check the performance of elements in the pipeline.
GST_DEBUG="GST_TRACER:7" GST_TRACERS="framerate" gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=input out_name=model_output \
    model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! queue ! \
  mlpostprocess type=yolox label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

```

### YOLOX — Live Camera with Bounding-Box (bbox) on Overlay

After loading the Lua configuration and starting the RTSP server, run the GStreamer pipeline below and view the detected bboxes on stream overlay with VLC.

```bash
# From preview buffer
# *_yolox_s_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! \
  amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
  mlinference2 in_name=input out_name=model_output \
    model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! queue ! \
  mlpostprocess type=yolox label=gstreamer/in/coco_class_names.txt \
    coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
  amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! \
  amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# *_yolox_s_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 in_name=images out_name=output model=model_garden/YOLOX/n1-655_yolox_s_act16.bin ! queue ! \
mlpostprocess type=yolox label=gstreamer/in/coco_class_names.txt coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# From pyramid buffer
# *_yolox_s_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 capture_type=pyramid ch_id=0 pyramid_layer=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 in_name=input out_name=model_output model=model_garden/YOLOX/n1-655_yolox_s_amba_optimized.bin ! queue ! \
mlpostprocess type=yolox label=gstreamer/in/coco_class_names.txt coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584

# *_yolox_s_act16.bin
gst-launch-1.0 amba_camsrc2 capture_type=pyramid ch_id=0 pyramid_layer=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 in_name=images out_name=output model=model_garden/YOLOX/n1-655_yolox_s_act16.bin ! queue ! \
mlpostprocess type=yolox label=gstreamer/in/coco_class_names.txt coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! amba_overlay_draw stream_id=0 sync_pts=1 osd_offset=0 osd_size=4163584
```

The pipeline flow is as follows:

1. Capture YUV from the canvas preview / pyramid buffer.
2. Preprocess to 640x640 RGBP.
3. Run NN inference (load and run the model).
4. Postprocess to obtain detection results with bbox information.
5. Generate drawn data from the NN results.
6. Draw boxes on the stream overlay (hardware).

Zero-copy from `amba_videoscale` / `amba_img_cvt` to `mlinference2` is enabled by default.  Refer to the pipeline log for details.

### RetinaFace — Live Camera with bbox / Face Points on Overlay

After loading the Lua configuration and starting the RTSP server, run the GStreamer pipeline below.  View the detected bboxes and face points on the stream overlay in VLC.

```bash
# *_retinaface_resnet50_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 in_name=input out_name=box+conf+face_point model=model_garden/RetinaFace/n1-655_retinaface_resnet50_amba_optimized.bin ! queue ! \
mlpostprocess type=retinaface label=gstreamer/in/coco_class_names.txt coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! amba_overlay_draw stream_id=0 sync_pts=0 osd_offset=0 osd_size=4163584

# *_retinaface_resnet50_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=0 ! amba_videoscale ! video/x-raw,width=640,height=640 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 in_name=input out_name=box+conf+face_point model=model_garden/RetinaFace/n1-655_retinaface_resnet50_act16.bin ! queue ! \
mlpostprocess type=retinaface label=gstreamer/in/coco_class_names.txt coord_res=1920x1080 conf_threshold=0.5 nms=0.45 top_k=100 ! queue ! \
amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.1920.1080;type:bbox;bbox:{font_name:/usr/share/fonts/google-droid-sans-fonts/DroidSans.ttf}" ! amba_overlay_draw stream_id=0 sync_pts=0 osd_offset=0 osd_size=4163584

```

### RTMPose — Live Camera with Pose Estimation on Overlay

After loading the Lua configuration and starting the RTSP server, run the Gstreamer pipeline below.  View the pose estimation on the stream overlay in VLC.

```bash
# *_rtmpose_m_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=192,height=256 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 use_mfd=false in_name=input out_name=simcc_y+simcc_x model=model_garden/RTMPose/n1-655_rtmpose_m_amba_optimized.bin ! queue ! \
mlpostprocess type=rtmpose coord_res=720x480 conf_threshold=0.3 ! queue ! amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:pose" ! \
amba_overlay_draw stream_id=2 sync_pts=1 osd_offset=0 osd_size=753664

# *_rtmpose_m_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=192,height=256 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 use_mfd=false in_name=input out_name=simcc_y+simcc_x model=model_garden/RTMPose/n1-655_rtmpose_m_act16.bin ! queue ! \
mlpostprocess type=rtmpose coord_res=720x480 conf_threshold=0.3 ! queue ! amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:pose" ! \
amba_overlay_draw stream_id=2 sync_pts=1 osd_offset=0 osd_size=753664

```

### DepthAnythingV2 — Live Camera with Depth on Overlay

After loading the Lua configuration and starting the RTSP server, run the Gstreamer pipeline below.
View the depth on the stream overlay in VLC.  Full screen or region of interest (ROI) is supported.

```bash
# Adjust coord_res in mlpostprocess and ROI in amba_draw_data_gen for drawn ROI

# Show with full resolution
# *_depthanything_v2_small_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 use_mfd=false in_name=image out_name=depth model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_amba_optimized.bin ! queue ! \
mlpostprocess type=depthanythingv2 coord_res=720x480 ! queue ! amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:depth" ! \
amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=753664

# *_depthanything_v2_small_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 use_mfd=false in_name=image out_name=depth model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_act16.bin ! queue ! \
mlpostprocess type=depthanythingv2 coord_res=720x480 ! queue ! amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.720.480;type:depth" ! \
amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=753664

# Show with half resolution
# *_depthanything_v2_small_amba_optimized.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 use_mfd=false in_name=image out_name=depth model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_amba_optimized.bin ! queue ! \
mlpostprocess type=depthanythingv2 coord_res=360x240 ! queue ! amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.360.240;type:depth" ! queue ! \
amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=200704

# *_depthanything_v2_small_act16.bin
gst-launch-1.0 amba_camsrc2 buf-id=2 ! amba_videoscale ! video/x-raw,width=224,height=224 ! queue ! amba_img_cvt ! video/x-raw,format=RGBP ! queue ! \
mlinference2 use_mfd=false in_name=image out_name=depth model=model_garden/DepthAnythingV2/n1-655_depthanything_v2_small_act16.bin ! queue ! \
mlpostprocess type=depthanythingv2 coord_res=360x240 ! queue ! amba_draw_data_gen osd="area_id:0;enable:1;roi:0.0.360.240;type:depth" ! queue ! \
amba_overlay_draw stream_id=2 sync_pts=0 osd_offset=0 osd_size=200704

```

### LongCLIP — Reference Embedding and Similarity

Only the image part of LongCLIP is covered in GStreamer.  LongCLIP produces image embeddings for similarity scoring.  First generate a reference embedding, then compare an image gallery against it:

```bash
# 1. Generate reference embedding
gst-launch-1.0 filesrc location=/home/lychee/Downloads/gstreamer/picture/ILSVRC2012/val_0005.JPEG ! jpegdec ! videoconvert ! video/x-raw,format=NV12 ! \
aspectratiocrop aspect-ratio=1/1 ! videoscale ! videoconvert ! video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
mlinference2 in_name=images out_name=image_features model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
mlpostprocess type=clip_image coord_res=224x224 ! filesink location=/tmp/ref_cat.bin

gst-launch-1.0 filesrc location=/home/lychee/Downloads/gstreamer/picture/ILSVRC2012/val_0020.JPEG ! jpegdec ! videoconvert ! video/x-raw,format=NV12 ! \
aspectratiocrop aspect-ratio=1/1 ! videoscale ! videoconvert ! video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
mlinference2 in_name=images out_name=image_features model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
mlpostprocess type=clip_image coord_res=224x224 ! filesink location=/tmp/ref_dog.bin

# 2. Search for the most similar image
# When reference-embedding is set, mlpostprocess will calculate the similarity score between the input image and the reference image.
# The loglevel can be set to 4 to show the similarity score.
GST_DEBUG=mlpostprocess:4 gst-launch-1.0 multifilesrc location=/home/lychee/Downloads/gstreamer/picture/ILSVRC2012/val_%04d.JPEG ! jpegdec ! videoconvert ! video/x-raw,format=NV12 ! \
aspectratiocrop aspect-ratio=1/1 ! videoscale ! videoconvert ! video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
mlinference2 in_name=images out_name=image_features model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
mlpostprocess type=clip_image coord_res=224x224 reference-embedding=/tmp/ref_cat.bin ! Fakesink

GST_DEBUG=mlpostprocess:4 gst-launch-1.0 multifilesrc location=/home/lychee/Downloads/gstreamer/picture/ILSVRC2012/val_%04d.JPEG ! jpegdec ! videoconvert ! video/x-raw,format=NV12 ! \
aspectratiocrop aspect-ratio=1/1 ! videoscale ! videoconvert ! video/x-raw,format=RGBP,width=224,height=224 ! queue ! \
mlinference2 in_name=images out_name=image_features model=model_garden/LongCLIP/n1-655_longclip_base_patch16_image_encoder_act16.bin ! queue ! \
mlpostprocess type=clip_image coord_res=224x224 reference-embedding=/tmp/ref_dog.bin ! Fakesink

```

When `reference-embedding` is set, `mlpostprocess` prints the cosine similarity
between the input image and the reference embedding.

## Troubleshooting


| Symptom                               | Likely Cause                                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `Package libamba-mcl-… was not found` | Wrong `AMBACPU` for the user's device, or SDK devel packages missing; refer to the [top-level README](../README.md) |
| Build errors / wrong paths            | Repository is not at `/WORK_path/amba_gst_plugins`, or `/WORK_path` is not an absolute path           |
| `gst-inspect-1.0 amba` empty          | Plugin not on `GST_PLUGIN_PATH`; run `ldconfig` after install                                         |


## Known Issues

- When loading a Lua configuration with `cam_control`, the Lychee desktop may go black and
recover automatically within about one minute.

## License

LGPL v2.0; refer to the `LICENSE` / copyright headers in the source tree.