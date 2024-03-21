# How to build ffmpeg-openvino
## Install openvino
[Get OpenVINO Toolkit](https://www.intel.com/content/www/us/en/developer/tools/openvino-toolkit/download.html?VERSION=v_2024_0_0&OP_SYSTEM=LINUX&DISTRIBUTION=ARCHIVE)
#### for example, use apt to install:
```shell
$ wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
$ sudo apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
$ echo "deb https://apt.repos.intel.com/openvino/2024 ubuntu22 main" | sudo tee /etc/apt/sources.list.d/intel-openvino-2024.list
$ sudo apt update
$ apt-cache search openvino
$ sudo apt install openvino-2024.0.0
```
## Build ffmpeg-openvino
openvino is supported by ffmpeg upstream, but there are some features,  which has not been accepted by upstream yet, stored in cartwheel.
```shell
$ git clone https://github.com/intel/cartwheel-ffmpeg --recursive
$ cd cartwheel-ffmpeg
$ git submodule update --init --recursive
$ cd ffmpeg
$ git am ../patches/*.patch
```
Build.
```shell
$ ./configure --enable-libopenvino
$ make && make install
```
## Get OpenVINO model
### [Open Model zoo](https://docs.openvino.ai/2024/documentation/legacy-features/model-zoo.html)
1. Install Python (version 3.6 or higher), [setuptools](https://pypi.org/project/setuptools/)
2. Install [openvino-dev](https://pypi.org/project/openvino-dev/) Python* package to obtain Model Optimizer and Post-Training Optimization Toolkit:
```
pip install openvino-dev
```
3. Download all models. There will be two folders: _intel_ and _public_. If omz_downloader is not added into your $PATH, you may find it at `~/.local/bin`.
```
omz_downloader --all
```
4. Convert models in _public_ to openvino. Please keep _public_ folder in current folder:
```
omz_converter --all
```
if it doesn't find mo.py, please manually set it.
```
omz_converter --all --mo my/openvino/path/model_optimizer/mo.py
```

## ffmpeg example command
[command-example](https://github.com/intel/cartwheel-ffmpeg/wiki/FFMpeg%E2%80%90DNN-for-Media-AI-workloads-(openvino,-pytorch,-tensorflow)#command-example)

## Advance usage
#### Convert other py/tf/onnx models to openvino. (make sure model's input/output format meet the ffmpeg-dnn's requirements)
[Convert to OpenVINO IR](https://docs.openvino.ai/2023.3/openvino_docs_OV_Converter_UG_prepare_model_convert_model_Convert_Model_IR.html)
```