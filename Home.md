Welcome to the pyprocrasternation wiki!
- https://plottable.readthedocs.io/en/latest/

https://twitter.com/DJSnM/status/1710867812481413492
Wrote some code to measure the 'sharpness' of images and try to identify frames which were best in focus (using the Laplacian method in OpenCV) - seems to be moderately successful. Focus drifts in and out, heat haze blurs the image, I’m taking 30 images per second and finding the best. 

What I do not get is this: would not all of this also work with continuous photos? Or does autofocus not work with pictures?
They might all be in a container file for „alternate photos“ but would have more bits.
Sure but the metric only compares well with similar scenes and with a video the scene changes slowly.
```
# this is pretty lame, but, it gets some results
# python code
import os
import re
import cv2 as cv
import numpy as np

path = 'E:/Video Assets/Fleet_week 2023'
obj = os.scandir(path)
paths = []
for entry in obj:
    if [http://entry.is](https://t.co/95HlDlgF12)_file():
        m = [http://re.search](https://t.co/zFrIIaZQND)(r'DSCN\d+\.MP4$',[http://entry.name](https://t.co/Xmj0arAevR))
        if(m):
            paths.append(path + "/" + [http://entry.name](https://t.co/Xmj0arAevR))

try:
    os.mkdir(path + "/sharp_images")
except:
    pass

im_idx = 0
for vfile in paths:
    c=cv.VideoCapture(vfile)
    r,m=[http://c.read](https://t.co/FO2AV4fMCM)()
    m = m.astype("float")
    lap_max = 0
    idx = 0
    while(c.isOpened()):
        r,f=[http://c.read](https://t.co/FO2AV4fMCM)()
        if(r==True):
            d_lap = cv.Laplacian(f,[http://cv.CV](https://t.co/JrKAICuQbD)_32F).var()
            print([idx,d_lap])
            if(d_lap > lap_max):
                lap_max = d_lap
                m = f
        else:
            break

        idx += 1
        if((idx % 100) == 0):
            cv.imwrite(path + "/sharp_images/" + str(im_idx)+ ".JPG",m)
            print(f"Writing image {im_idx}")
            im_idx += 1
            lap_max = 0

    cv.imwrite(path + "/sharp_images/" + str(im_idx)+ ".JPG",m)
    im_idx += 1
```

## Mapping
- Leafmap https://twitter.com/giswqs/status/1674055017219735552  https://github.com/opengeos/leafmap  https://leafmap.org/
- https://walker-data.com/posts/pygris-arcgis/