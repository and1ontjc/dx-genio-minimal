YOLOv8 Minimal Example (DXRT + OpenCV)

A clean, self‑contained C++ example demonstrating how to run a YOLOv8 model using DXRT and OpenCV on the MediaTek Genio / Yocto Scarthgap toolchain.

This folder contains only the essential source files and a minimal CMake configuration.
It is intended as a stable base for further development, without the complexity of the full DeepX example suite.
📁 Folder Structure
Code

dx-yolov8-minimal/
│
├── CMakeLists.txt
├── yolov8_sync.cpp
├── yolov8_postprocess.cpp
├── yolov8_postprocess.h
├── common_util.cpp
├── common_util.hpp
├── common_util_inline.hpp
└── cxxopts.hpp

Everything required to build the example is included locally — no external dependencies beyond DXRT and OpenCV from the SDK.
🛠️ Prerequisites

This project assumes:

    You are using the MediaTek DXRT SDK installed under:
    Code

    /opt/rity-demo/latest-dxrt/

    You have sourced the SDK environment (optional but recommended):
    bash

    source /opt/rity-demo/latest-dxrt/environment-setup-armv8a-poky-linux

    You have a YOLOv8 .dxnn model compiled for DXRT.

🚀 Building the Example

From inside the project folder:
bash

mkdir build
cd build

cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=/opt/rity-demo/latest-dxrt/sysroots/x86_64-pokysdk-linux/usr/share/cmake/OEToolchainConfig.cmake \
  -DCMAKE_BUILD_TYPE=Debug \
  -G Ninja

ninja

If successful, the binary will be created as:
Code

./yolov8_sync

▶️ Running the Example

Basic usage:
bash

./yolov8_sync \
  --model_path /path/to/model.dxnn \
  --image_path /path/to/image_or_folder

Supported input sources:

    Single image (--image_path)

    Directory of images (--image_path)

    Video file (--video_path)

    Camera (--camera_index)

    RTSP stream (--rtsp_url)

Optional flags:

    --loop N

    --save_video

    --no-display

Example:
bash

./yolov8_sync \
  --model_path yolov8s.dxnn \
  --image_path samples/

📦 What This Example Demonstrates

    Loading and running a YOLOv8 DXRT model

    Preprocessing (letterbox, resize, padding)

    Postprocessing (decoding, NMS, box transformation)

    Rendering bounding boxes with OpenCV

    Measuring performance (latency, FPS)

    Clean filesystem handling using std::filesystem

    Minimal, modern CMake setup

This project avoids:

    DeepX’s complex CMake logic

    Release-mode OpenCV metadata issues

    Deprecated <experimental/filesystem>

    Unnecessary OpenCV modules

    190+ example targets

🧩 Extending This Project

This folder is designed to be a stable foundation for:

    Adding new models

    Integrating custom postprocessing

    Building a full application

    Porting to a larger codebase

    Sharing with teammates

To add new modules, simply:

    Drop your .cpp / .hpp files into the folder

    Add them to add_executable() in CMakeLists.txt

    Rebuild
