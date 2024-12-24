pre-trained
```
./darknetp detector train -pp_start 4 -pp_end 13 cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights
```

predict
```
darknetp detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg
```



