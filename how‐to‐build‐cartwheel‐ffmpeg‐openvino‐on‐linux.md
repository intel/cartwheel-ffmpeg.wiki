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
### Open Model zoo
[Model Zoo](https://docs.openvino.ai/2024/documentation/legacy-features/model-zoo.html)
### Convert from other framework
[Convert to OpenVINO IR](https://docs.openvino.ai/2023.3/openvino_docs_OV_Converter_UG_prepare_model_convert_model_Convert_Model_IR.html)


## ffmpeg example command
```shell
$ ffmpeg -i input.mp4 -vf dnn_processing=dnn_backend=openvino:model=model.xml:input=input_name:output=output_name:backend_configs=device=GPU,format=yuv420p output.mp4
```