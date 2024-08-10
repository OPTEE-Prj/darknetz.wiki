```
# darknetp detector train cfg/voc.data cfg/yolov3-tiny.cfg /mnt/host/share/manjae/darknet53.conv.74
Prepare session with the TA
Begin darknet
yolov3-tiny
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
Loading weights from /mnt/host/share/manjae/darknet53.conv.74...Done!
Learning Rate: 0.001, Momentum: 0.9, Decay: 0.0005
Resizing
384
Loaded: 0.137260 seconds
Region 16 Avg IOU: 0.586457, Class: 0.499590, Obj: 0.499455, No Obj: 0.499591, .5R: 1.000000, .75R: 0.000000,  count: 1
Region 23 Avg IOU: 0.697199, Class: 0.498438, Obj: 0.500296, No Obj: 0.500031, .5R: 0.666667, .75R: 0.666667,  count: 3

darknetp: TEEC_InvokeCommand(backward_back_add) failed 0xffff000c origin 0x4
```









```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/share/manjae$ ls
2007_test.txt  VOCdevkit  darknet53.conv.74  labels  train.txt
```


manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/cfg$ vi yolov3-tiny.cfg 

80==>20
수정


```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/optee_examples/darknetz$ ag TA_DATA_SI
ta/include/user_ta_header_defines.h
20:#define TA_DATA_SIZE                 (10 * 1024 * 1024)
```
```
/* Provisioned stack size */
#define TA_STACK_SIZE			(2 * 1024 * 1024)

/* Provisioned heap size for TEE_Malloc() and friends */
#define TA_DATA_SIZE			(15 * 1024 * 1024)
```


qemu_v8.mk 파일
```
QEMU_MEM ?= 2048  # 2GB 메모리 할당

CFG_TEE_RAM_VA_SIZE ?= 0x02000000  # 32 MiB로 설정
CFG_TEE_RAM_SIZE ?= 0x02000000     # 32 MiB로 설정
```

