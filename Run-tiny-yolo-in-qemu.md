Detection Using A Pre-Trained Model

```
git clone https://github.com/pjreddie/darknet
cd darknet
make
```

Tiny YOLOv3
We have a very small model as well for constrained environments, yolov3-tiny. To use this model, first download the weights:
```
wget https://pjreddie.com/media/files/yolov3-tiny.weights
```

In QEMU
copy `coco.data` and `yolov3-tiny.cfg` files from darknet project.
```
# pwd
/root/cfg
# ls
cifar.data           mnist.dataset        vgg-7_cifar10.cfg
cifar100.data        mnist_lenet.cfg      vgg-7_cifar100.cfg
cifar_small.cfg      mnist_lenet_bak.cfg  yolov3-tiny.cfg
coco.data            vgg-7.cfg
```
copy `yolov3-tiny.weights` from darknet project
```
# pwd
/root
# ls
cfg                  models               yolov3-tiny.weights
data                 predictions.jpg
```
copy `labels` directory and sample image(`dog.jpg`) from darknet project

```
# darknetp detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg
Prepare session with the TA
Begin darknet
layer     filters    size              input                output
    0 conv     16  3 x 3 / 1   416 x 416 x   3   ->   416 x 416 x  16  0.150 BFLOPs
    1 max          2 x 2 / 2   416 x 416 x  16   ->   208 x 208 x  16
    2 conv     32  3 x 3 / 1   208 x 208 x  16   ->   208 x 208 x  32  0.399 BFLOPs
    3 max          2 x 2 / 2   208 x 208 x  32   ->   104 x 104 x  32
    4 conv     64  3 x 3 / 1   104 x 104 x  32   ->   104 x 104 x  64  0.399 BFLOPs
    5 max          2 x 2 / 2   104 x 104 x  64   ->    52 x  52 x  64
    6 conv    128  3 x 3 / 1    52 x  52 x  64   ->    52 x  52 x 128  0.399 BFLOPs
    7 max          2 x 2 / 2    52 x  52 x 128   ->    26 x  26 x 128
    8 conv    256  3 x 3 / 1    26 x  26 x 128   ->    26 x  26 x 256  0.399 BFLOPs
    9 max          2 x 2 / 2    26 x  26 x 256   ->    13 x  13 x 256
   10 conv    512  3 x 3 / 1    13 x  13 x 256   ->    13 x  13 x 512  0.399 BFLOPs
   11 max          2 x 2 / 1    13 x  13 x 512   ->    13 x  13 x 512
   12 conv   1024  3 x 3 / 1    13 x  13 x 512   ->    13 x  13 x1024  1.595 BFLOPs
   13 conv    256  1 x 1 / 1    13 x  13 x1024   ->    13 x  13 x 256  0.089 BFLOPs
   14 conv    512  3 x 3 / 1    13 x  13 x 256   ->    13 x  13 x 512  0.399 BFLOPs
   15 conv    255  1 x 1 / 1    13 x  13 x 512   ->    13 x  13 x 255  0.044 BFLOPs
   16 yolo
   17 route  13
   18 conv    128  1 x 1 / 1    13 x  13 x 256   ->    13 x  13 x 128  0.011 BFLOPs
   19 upsample            2x    13 x  13 x 128   ->    26 x  26 x 128
   20 route  19 8
   21 conv    256  3 x 3 / 1    26 x  26 x 384   ->    26 x  26 x 256  1.196 BFLOPs
   22 conv    255  1 x 1 / 1    26 x  26 x 256   ->    26 x  26 x 255  0.088 BFLOPs
   23 yolo
workspace_size=24920064
Loading weights from yolov3-tiny.weights...Done!
data/dog.jpg: Predicted in 28.402012 seconds.
dog: 57%
car: 52%
truck: 56%
car: 62%
bicycle: 59%
```