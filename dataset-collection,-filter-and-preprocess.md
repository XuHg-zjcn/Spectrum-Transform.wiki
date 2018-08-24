# dataset collection
I taked thousands of photo using my FLIR Camera, used exiftool get the visible and thermal image eath photo
# dataset filter
some photo not to train
* befor hacked thermal resolution to 320x240
* visible or thermal image is bad
  * visible image
    * dark
    * bad block
    * blur
    * mask
    * EMI
  * thermal image
    * look like noise
## some filtered image
![dark image](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/dark-FLIR8326.jpg)

gain the image, most area still black, and appear color blocks

![image with bad block](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/badblock-FLIR8858.jpg)
 
bottom of image is broken, big size visible image file usually have this problem

![blur image](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/mohu-FLIR9189.jpg)

blur image

![image with mask](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/mask-FLIR9848.jpg)

mask

![EMI](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/EMI-FLIR8306.jpg)

Electromagnetic Interference

![thermal image look like nosie](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/thermal_look_like_nosie-FLIR10251.png)

thermal image look like noise

![double forward slash in thermal image seriously](https://github.com/XuHg-zjcn/Spectrum-Transform/raw/master/image_collection_example/double_forward_slash-FLIR9541.png)

double forward slash in thermal image seriously, I'm will remove it, but not now