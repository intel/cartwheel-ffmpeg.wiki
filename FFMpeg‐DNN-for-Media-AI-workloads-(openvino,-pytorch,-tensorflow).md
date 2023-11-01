# Architecture Diagram
![image](https://github.com/intel-innersource/libraries.media.middleware.cartwheel.ffmpeg/assets/39874721/c1e0f704-bd4a-48ef-a8c4-bd99cb7d7a03)


# Model Support List
Based on [open_model_zoo release 2023.0](https://github.com/openvinotoolkit/open_model_zoo/tree/2023.0.0)
## * Detection

Models | Framework | Validated on iGPU    (Inference) | Validated on dGPU    (Inference)
-- | -- | -- | --
retinanet | OpenVino | FP16, FP32 | FP16, FP32
face-detection-0200 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-detection-0202 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-detection-0204 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-detection-adas-0001 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-detection-retail-0004 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-detection-retail-0005 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-detection-retail-0044 | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-ssd | OpenVino | FP16, FP32 | FP16, FP32
pedestrian-and-vehicle-detector-adas-0001 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
pedestrian-detection-adas-0002 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
pelee-coco | OpenVino | FP16, FP32 | FP16, FP32
person-detection-0200 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-detection-0201 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-detection-0202 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-detection-retail-0013 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-vehicle-bike-detection-2000 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-vehicle-bike-detection-2001 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-vehicle-bike-detection-2002 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-vehicle-bike-detection-crossroad-0078 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-vehicle-bike-detection-crossroad-1016 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
product-detection-0001 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
ssd_mobilenet_v1_coco | OpenVino | FP16, FP32 | FP16, FP32
ssd_mobilenet_v1_fpn_coco | OpenVino | FP16, FP32 | FP16, FP32
ssd300 | OpenVino | FP16, FP32 | FP16, FP32
ssd512 | OpenVino | FP16, FP32 | FP16, FP32
ssdlite_mobilenet_v2 | OpenVino | FP16, FP32 | FP16, FP32
vehicle-detection-0200 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
vehicle-detection-0201 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
vehicle-detection-0202 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
vehicle-detection-adas-0002 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
vehicle-license-plate-detection-barrier-0106 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
vehicle-license-plate-detection-barrier-0123 | OpenVino | FP16, FP32 | FP16, FP32

## * Classification

Models | Framework | Validated on iGPU    (Inference) | Validated on dGPU    (Inference)
-- | -- | -- | --
alexnet | OpenVino | FP16, FP32 | FP16, FP32
anti-spoof-mn3 | OpenVino | FP16, FP32 | FP16, FP32
caffenet | OpenVino | FP16, FP32 | FP16, FP32
convnext-tiny | OpenVino | FP16, FP32 | FP16, FP32
densenet-121 | OpenVino | FP16, FP32 | FP16, FP32
densenet-121-tf | OpenVino | FP16, FP32 | FP16, FP32
dla-34 | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v1 | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v1-tf | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v2 | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v2-tf | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v3 | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v3-pytorch | OpenVino | FP16, FP32 | FP16, FP32
googlenet-v4-tf | OpenVino | FP16, FP32 | FP16, FP32
hbonet-0.25 | OpenVino | FP16, FP32 | FP16, FP32
hbonet-1.0 | OpenVino | FP16, FP32 | FP16, FP32
inception-resnet-v2-tf | OpenVino | FP16, FP32 | FP16, FP32
netvlad-tf | OpenVino | FP16, FP32 | FP16, FP32
nfnet-f0 | OpenVino | FP16, FP32 | FP16, FP32
octave-resnet-26-0.25 | OpenVino | FP16, FP32 | FP16, FP32
open-closed-eye-0001 | OpenVino | FP16, FP32 | FP16, FP32
regnetx-3.2gf | OpenVino | FP16, FP32 | FP16, FP32
se-inception | OpenVino | FP16, FP32 | FP16, FP32
se-resnet-50 | OpenVino | FP16, FP32 | FP16, FP32
se-resnext-50 | OpenVino | FP16, FP32 | FP16, FP32
shufflenet-v2-x0.5 | OpenVino | FP16, FP32 | FP16, FP32
shufflenet-v2-x1.0 | OpenVino | FP16, FP32 | FP16, FP32
Sphereface | OpenVino | FP16, FP32 | FP16, FP32
squeezenet1.0 | OpenVino | FP16, FP32 | FP16, FP32
squeezenet1.1 | OpenVino | FP16, FP32 | FP16, FP32
swin-tiny-patch4-window7-224 | OpenVino | FP16, FP32 | FP16, FP32
swin-tiny-patch4-window7-224 | OpenVino | FP16, FP32 | FP16, FP32
t2t-vit-14 | OpenVino | FP16, FP32 | FP16, FP32
vehicle-reid-0001 | OpenVino | FP16, FP32 | FP16, FP32
vgg16 | OpenVino | FP16, FP32 | FP16, FP32
vgg19 | OpenVino | FP16, FP32 | FP16, FP32
repvgg-a0 | OpenVino | FP16, FP32 | FP16, FP32
repvgg-b1 | OpenVino | FP16, FP32 | FP16, FP32
repvgg-b3 | OpenVino | FP16, FP32 | FP16, FP32
resnest-50-pytorch | OpenVino | FP16, FP32 | FP16, FP32
resnet-18-pytorch | OpenVino | FP16, FP32 | FP16, FP32
resnet18-xnor-binary-onnx-0001 | OpenVino | FP16, FP32 | FP16, FP32
resnet-34-pytorch | OpenVino | FP16, FP32 | FP16, FP32
resnet50-binary-0001 | OpenVino | FP16, FP32 | FP16, FP32
resnet-50-pytorch | OpenVino | FP16, FP32 | FP16, FP32
resnet-50-tf | OpenVino | FP16, FP32 | FP16, FP32
efficientnet-v2-b0 | OpenVino | FP16, FP32 | FP16, FP32
efficientnet-v2-s | OpenVino | FP16, FP32 | FP16, FP32
efficientnet-b0-pytorch | OpenVino | FP16, FP32 | FP16, FP32
levit-128s | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v1-1.0-224-tf | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v2-pytorch | OpenVino | FP16, FP32 | FP16, FP32
face-recognition-resnet100-arcface-onnx | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v1-0.25-128 | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v1-1.0-224 | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v2 | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v2-1.0-224 | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v2-1.4-224 | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v3-large-1.0-224-paddle | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v3-large-1.0-224-tf | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v3-small-1.0-224-paddle | OpenVino | FP16, FP32 | FP16, FP32
mobilenet-v3-small-1.0-224-tf | OpenVino | FP16, FP32 | FP16, FP32
person-reidentification-retail-0277 | OpenVino | FP16, FP32 | FP16, FP32
person-reidentification-retail-0288 | OpenVino | FP16, FP32 | FP16, FP32
image-retrieval-0001 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
weld-porosity-detection-0001 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
face-reidentification-retail-0095 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
facial-landmarks-35-adas-0002 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-attributes-recognition-crossroad-0234 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-reidentification-retail-0286 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32
person-reidentification-retail-0287 | OpenVino | FP16-INT8, FP16, FP32 | FP16-INT8, FP16, FP32


## * Image Processing
Models | Framework | Validated on iGPU    (Inference) | Validated on dGPU    (Inference)
-- | -- | -- | --
basicVSR | libtorch | - | inference
basicVSR++ | libtorch | - | inference
RVRT | libtorch | - | inference
fast-neural-style-mosaic-onnx | OpenVino | FP16, FP32 | FP16, FP32
fbcnn | OpenVino | FP16, FP32 | FP16, FP32