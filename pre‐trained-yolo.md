pre-trained
```
./darknetp detector train -pp_start 4 -pp_end 13 cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights
./darknetp detector train -pp_start 8 -pp_end 24 cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights
darknet detector train cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights
gdbserver :12345 darknetp detector train -pp_start 22 -pp_end 22 cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights -clear
```

```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root$ ll
total 34652
drwxr-xr-x  6 manjaecho manjaecho     4096 Dec 24 23:49 ./
drwxr-xr-x 17 manjaecho manjaecho     4096 Aug  9 17:28 ../
-rw-r--r--  1 manjaecho manjaecho    12292 Jul  6 10:47 .DS_Store
drwxr-xr-x  8 manjaecho manjaecho     4096 Jul  6 10:47 .git/
-rw-r--r--  1 manjaecho manjaecho       66 Jul  6 10:47 .gitattributes
drwxr-xr-x  2 manjaecho manjaecho     4096 Dec 24 23:42 cfg/
drwxr-xr-x  5 manjaecho manjaecho     4096 Jul  6 10:47 data/
drwxr-xr-x  3 manjaecho manjaecho     4096 Jul  6 10:47 models/
-rw-r--r--  1 manjaecho manjaecho 35434956 Dec  8  2023 yolov3-tiny.weights
```
**Sharing folder**
```
# pwd
/mnt/host/share
# ls -al
total 24
drwxr-xr-x    6 1000     1000          4096 Aug 10 01:50 .
drwxr-xr-x   23 1000     1000          4096 Dec 24 14:20 ..
drwxr-xr-x    2 1000     1000          4096 Aug  9 12:53 bakup
drwxr-xr-x    5 1000     1000          4096 Aug 10 01:50 darknetz
drwxr-xr-x    4 1000     1000          4096 Aug  9 13:44 manjae
drwxr-xr-x    6 1000     1000          4096 Aug  9 14:00 root
# cd manjae/
# ls
2007_test.txt      darknet53.conv.74  train.txt
VOCdevkit          labels
#
```
===================================================================================================
```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/cfg$ cat coco.data
classes= 80
train  = /mnt/host/share/mjcho/data/train.txt
valid  = /mnt/host/share/mjcho/data/valid.txt
#valid = data/coco_val_5k.list
names = /mnt/host/share/mjcho/data/coco.names
backup = /mnt/host/share/mjcho/backup
eval=coco

```
```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/cfg$ cat yolov3-tiny.cfg
[net]
# Testing
batch=1
subdivisions=1
# Training
batch=64
subdivisions=2
width=416
height=416
channels=3
momentum=0.9
decay=0.0005
angle=0
saturation = 1.5
exposure = 1.5
hue=.1

learning_rate=0.001
burn_in=1000
max_batches = 500200
policy=steps
steps=400000,450000
scales=.1,.1

[convolutional]
batch_normalize=1
filters=16
size=3
stride=1
pad=1
activation=leaky

[maxpool]
size=2
stride=2

[convolutional]
batch_normalize=1
filters=32
size=3
stride=1
pad=1
activation=leaky

[maxpool]
size=2
stride=2

[convolutional]
batch_normalize=1
filters=64
size=3
stride=1
pad=1
activation=leaky

[maxpool]
size=2
stride=2

[convolutional]
batch_normalize=1
filters=128
size=3
stride=1
pad=1
activation=leaky

[maxpool]
size=2
stride=2

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[maxpool]
size=2
stride=2

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[maxpool]
size=2
stride=1

[convolutional]
batch_normalize=1
filters=1024
size=3
stride=1
pad=1
activation=leaky

###########

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[convolutional]
size=1
stride=1
pad=1
filters=255
activation=linear



[yolo]
mask = 3,4,5
anchors = 10,14,  23,27,  37,58,  81,82,  135,169,  344,319
classes=80
num=6
jitter=.3
ignore_thresh = .7
truth_thresh = 1
random=1

[route]
layers = -4

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[upsample]
stride=2

[route]
layers = -1, 8

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[convolutional]
size=1
stride=1
pad=1
filters=255
activation=linear

[yolo]
mask = 0,1,2
anchors = 10,14,  23,27,  37,58,  81,82,  135,169,  344,319
classes=80
num=6
jitter=.3
ignore_thresh = .7
truth_thresh = 1
random=1
```
```
layer     filters    size              input                output
    0 conv     
    1 max
    2 conv
    3 max
    4 conv
    5 max
    6 conv
    7 max
    8 conv
    9 max
   10 conv
   11 max
   12 conv
   13 conv
   14 conv
   15 conv  (yolo layer index:16)
   16 yolo
   17 route
   18 conv
   19 upsample
   20 route
   21 conv
   22 conv
   23 yolo

```



predict
```
darknetp detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg
```



