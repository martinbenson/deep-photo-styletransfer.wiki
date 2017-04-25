---

Requirements: 

* [GIMP](https://www.gimp.org/)

* [G'MIC](http://gmic.eu/gimp.shtml)

---

Once you have installed GIMP, and the G'MIC plug-in, you are ready to begin making masks!

For this guide, we'll use this photo from NASA's website: https://www.nasa.gov/sites/default/files/thumbnails/image/getz_photo_2016310_lrg.jpg

There are a variety of GIMP tools we can use to construct the mask images, but non of them are perfect: 

* [GIMP Selection Tool](https://docs.gimp.org/en/gimp-tools-selection.html)

* [GIMP Threshold Tool](https://docs.gimp.org/en/gimp-tool-threshold.html)

* GIMP G'MIC Interactive Foreground Extraction tool

## **Step 1:**

Load the image into GIMP, and navigate to the Interactive Foreground Extraction tool located at: `Filters->G’MIC->Contours->Extract foreground [interactive]`.

Use the default settings for the tool and select "Ok": 

![](https://i.imgur.com/RtbZ2J1.png)

After selecting "Ok", a window will pop up with your image like this: 

![](https://i.imgur.com/9B85C6o.png)

Now left click on the areas of the image containing what you want to "keep" to create green dots. Right click on the areas that represent a different object, or separate region of the image, to create a red dot. Place a few of each kind of colored dots on your image like so: 

![](https://i.imgur.com/XDyXib9.png)

Then press the "Spacebar" key to see how well the algorithm was able to separate the objects as you intended: 

![](https://i.imgur.com/JcfhJNm.png)


