# How to build ffmpeg-openvino
## install openvino
https://docs.openvino.ai/2023.0/openvino_docs_install_guides_overview.html?ENVIRONMENT=RUNTIME&OP_SYSTEM=LINUX&VERSION=v_2023_0_2&DISTRIBUTION=APT
#### for example, use apt to install:
```shell
$ wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
$ sudo apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
$ echo "deb https://apt.repos.intel.com/openvino/2023 ubuntu22 main" | sudo tee /etc/apt/sources.list.d/intel-openvino-2023.list
$ sudo apt update
$ apt-cache search openvino
$ sudo apt install openvino-2023.0.2
```
## get ffmpeg-openvino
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
## ffmpeg example command
```shell
$ ffmpeg -i input.mp4 -vf dnn_processing=dnn_backend=openvino:model=model.xml:input=input_name:output=output_name:backend_configs=device=GPU,format=yuv420p output.mp4
```