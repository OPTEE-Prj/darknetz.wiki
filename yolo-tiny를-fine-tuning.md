


wget https://pjreddie.com/media/files/VOCtest_06-Nov-2007.tar
tar xf VOCtest_06-Nov-2007.tar


```python
import xml.etree.ElementTree as ET
import pickle
import os
from os import listdir, getcwd
from os.path import join

#sets=[('2012', 'train'), ('2012', 'val'), ('2007', 'train'), ('2007', 'val'), ('2007', 'test')]
sets=[('2007', 'test')]
```


```
manjaecho@BOOK-ONJSU68FMQ:~/devel/yolo$ cat train.txt | head
/home/manjaecho/devel/yolo/VOCdevkit/VOC2007/JPEGImages/000001.jpg
/home/manjaecho/devel/yolo/VOCdevkit/VOC2007/JPEGImages/000002.jpg
/home/manjaecho/devel/yolo/VOCdevkit/VOC2007/JPEGImages/000003.jpg
/home/manjaecho/devel/yolo/VOCdevkit/VOC2007/JPEGImages/000004.jpg
```
총 4952개


```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/cfg$ cat coco.data 
classes= 80
train  = /home/pjreddie/data/coco/trainvalno5k.txt
valid  = coco_testdev
#valid = data/coco_val_5k.list
names = data/coco.names
backup = /home/pjreddie/backup/
eval=coco
```


mount -t 9p -o trans=virtio host /mnt/host

```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/cfg$ cat voc.data 
classes= 20
train  = data/manjae/train.txt
valid  = data/manjae/2007_test.txt
#valid = data/coco_val_5k.list
names = data/coco.names
backup = /mnt/host/share/bakup/
```
```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ cp ~/devel/yolo/train.txt . -rf
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ cp ~/devel/yolo/2007_test.txt . -rf
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ cp ~/devel/yolo/VOCdevkit/VOC2007/JPEGImages/ . -rf
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ ls
2007_test.txt  JPEGImages  train.txt
```

`%s/\/home\/manjaecho\/devel\/yolo\/VOCdevkit\/VOC2007\//\/root\/data\/manjae\//g`
```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ vi train.txt 
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ cat train.txt |head
/root/data/manjae/JPEGImages/000001.jpg
/root/data/manjae/JPEGImages/000002.jpg
/root/data/manjae/JPEGImages/000003.jpg
/root/data/manjae/JPEGImages/000004.jpg
/root/data/manjae/JPEGImages/000006.jpg
/root/data/manjae/JPEGImages/000008.jpg
/root/data/manjae/JPEGImages/000010.jpg
/root/data/manjae/JPEGImages/000011.jpg
/root/data/manjae/JPEGImages/000013.jpg
/root/data/manjae/JPEGImages/000014.jpg
```

```
manjaecho@BOOK-ONJSU68FMQ:~/devel/optee64/out-br/target/root/data/manjae$ cat 2007_test.txt |head
/root/data/manjae/JPEGImages/000001.jpg
/root/data/manjae/JPEGImages/000002.jpg
/root/data/manjae/JPEGImages/000003.jpg
/root/data/manjae/JPEGImages/000004.jpg
/root/data/manjae/JPEGImages/000006.jpg
/root/data/manjae/JPEGImages/000008.jpg
/root/data/manjae/JPEGImages/000010.jpg
/root/data/manjae/JPEGImages/000011.jpg
/root/data/manjae/JPEGImages/000013.jpg
/root/data/manjae/JPEGImages/000014.jpg
```

원래는 train data와 test data는 달라야함.

