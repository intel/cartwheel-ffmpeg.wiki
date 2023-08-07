Welcome to the cartwheel-ffmpeg wiki!

### [FFmpeg*](http://ffmpeg.org/)

The leading and most widely adopted open source multimedia framework is able to decode, encode, transcode, mux, demux, stream, filter, and play almost anything that humans and machines have created. FFmpeg supports the most obscure, old formats up to the most advanced stage. It's also highly portable under a wide variety of build environments, machine architectures, and configurations.

Intel helps develop and supply patches to support video hardware acceleration on Intel® GPUs in ffmpeg-vaapi, ffmpeg-qsv, ffmpeg-ocl, and other plug-ins shown in Figure 1.
![image](https://github.com/intel/cartwheel-ffmpeg/assets/7791504/b37c6884-9c5a-4acd-b303-38f57da22fcd)
Figure 1. FFmpeg framework and plug-ins

### [Video Acceleration API for Fmpeg](http://trac.ffmpeg.org/wiki/Hardware/VAAPI)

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

### [how to build cartwheel ffmpeg](https://github.com/intel/cartwheel-ffmpeg/wiki/how-to-build-cartwheel-ffmpeg)

### [cartwheel ffmpeg history release](https://github.com/intel/cartwheel-ffmpeg/wiki/history-release)