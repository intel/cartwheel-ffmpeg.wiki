Welcome to the cartwheel-ffmpeg wiki!

### [FFmpeg*](http://ffmpeg.org/)

The leading and most widely adopted open source multimedia framework is able to decode, encode, transcode, mux, demux, stream, filter, and play almost anything that humans and machines have created. FFmpeg supports the most obscure, old formats up to the most advanced stage. It's also highly portable under a wide variety of build environments, machine architectures, and configurations.

Intel helps develop and supply patches to support video hardware acceleration on Intel® GPUs in ffmpeg-vaapi, ffmpeg-qsv, ffmpeg-ocl, and other plug-ins shown in Figure 1 and 2.
<img width="1127" alt="ffmpeggstreamer media stack call diagram slide1" src="https://github.com/intel/cartwheel-ffmpeg/assets/7791504/5b7a8ee3-8d16-4198-955d-bcbb2c17ae67">
Figure 1. Linux FFmpeg framework and plug-ins
<img width="1206" alt="ffmpeggstreamer media stack call diagram slide2" src="https://github.com/intel/cartwheel-ffmpeg/assets/7791504/2311f312-404f-4bfb-9b6e-3fd3de369b44">
Figure 2. Windows FFmpeg framework and plug-ins

### [Video Acceleration API for FFmpeg](http://trac.ffmpeg.org/wiki/Hardware/VAAPI)

Supply hardware acceleration based on the low-level VAAPI interface with this FFmpeg plug-in. It takes advantage of the industry-standard VAAPI to run high-performance video codecs, video processing, and transcoding capabilities on an Intel GPU.

### [Intel® Quick Sync Video for FFmpeg](http://trac.ffmpeg.org/wiki/Hardware/VAAPI)

This FFmpeg plug-in supplies hardware acceleration based on Intel GPUs. It provides a high-performance video codec, video processing, and transcoding capability based on the Intel® oneAPI Video Processing Library or Intel® Media SDK.

Intel VPL Repository on GitHub
* [Intel® oneAPI Video Processing Library (oneVPL)](https://github.com/oneapi-src/oneVPL)
* [Intel® oneVPL GPU Runtime](https://github.com/oneapi-src/oneVPL-intel-gpu)

Intel Media SDK Repository on GitHub
* [Intel Media SDK Repository on GitHub*](https://github.com/Intel-Media-SDK/MediaSDK)

### OpenCL™ Standard for FFmpeg

You can provide hardware acceleration based on the industrial OpenCL™ standard for CPUs and GPUs with this FFmpeg plug-in. It's used to accelerate video-processing filters.

### Distributed License LGPLv2.1

### [how to build cartwheel ffmpeg on Linux](https://github.com/intel/cartwheel-ffmpeg/wiki/how-to-build-cartwheel-ffmpeg-on-Linux)
### [how to build cartwheel ffmpeg on Windows](https://github.com/intel/cartwheel-ffmpeg/wiki/how-to-build-cartwheel-ffmpeg-on-Windows)
### [how‐to‐build‐cartwheel‐ffmpeg‐openvino‐on‐linux](https://github.com/intel/cartwheel-ffmpeg/wiki/how%E2%80%90to%E2%80%90build%E2%80%90cartwheel%E2%80%90ffmpeg%E2%80%90openvino%E2%80%90on%E2%80%90linux)
### [how‐to‐build‐cartwheel‐ffmpeg‐libtorch‐on‐linux](https://github.com/intel/cartwheel-ffmpeg/wiki/how%E2%80%90to%E2%80%90build%E2%80%90cartwheel%E2%80%90ffmpeg%E2%80%90libtorch%E2%80%90on%E2%80%90linux)
### [FFMpeg Windows CAPs on Different Backends (QSV, vaapi, d3d11)](https://github.com/intel/cartwheel-ffmpeg/wiki/FFMpeg-Windows-CAPs-on-Different-Backends-(QSV,-vaapi,-d3d11))
### [cartwheel ffmpeg history release](https://github.com/intel/cartwheel-ffmpeg/wiki/history-release)
