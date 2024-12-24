pre-trained
```
./darknetp detector train -pp_start 4 -pp_end 13 cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights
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


predict
```
darknetp detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg
```



