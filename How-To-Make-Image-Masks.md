---

# How To Create Image Masks With Free And Open Source Tools:

---

Requirements: 

* [GIMP](https://www.gimp.org/)

* [G'MIC](http://gmic.eu/gimp.shtml)

---

Once you have installed GIMP, and the G'MIC plug-in, you are ready to begin making masks!

For this guide, we'll use this photo from NASA's website: 

![](https://www.nasa.gov/sites/default/files/thumbnails/image/getz_photo_2016310_lrg.jpg)

Link: https://www.nasa.gov/sites/default/files/thumbnails/image/getz_photo_2016310_lrg.jpg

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

In the Example image, it worked pretty good but failed to include a darker area on the ice sheet. To fix this, you can place another green dot on the area:

![](https://i.imgur.com/VWn6iiD.png)

Then press the spacebar key again to calculate the new selected area:

![](https://i.imgur.com/EAZd2Gv.png)

When you have the area you want selected, and don't need to change the dot locations, then you can press the 'Enter" key to process the changes permanently. The process may take a short amount of time to complete, but when it's done, you will have two new layers. One layer is the area selected by the green dots, and the other layer is the area selected by the red dots: 

![](https://i.imgur.com/lVKIS3F.png)


## **Step 2:**

Duplicate the layer you intend to work with first so that you have it as reference, and backup for later: 

![](https://i.imgur.com/LVKTxHF.png)

Now select the layer you are working with, and navigate the the Threshold Tool, and select it: 

![](https://i.imgur.com/i5PY9Vb.png)

You have two choices here, either `0` for value 1 and `255` for value 2 (white), or `255` for both values (black). Your color choice here does not matter, as you can easily change it later on: 

<p align='center'>
  <img src='https://i.imgur.com/SF1hgpS.png' height='378' width='290'/>
  <img src='https://i.imgur.com/8cnzD1A.png' height='378' width='290'/>
</p>


Now repeat the Threshold tool step for the other layer as well: 

![](https://i.imgur.com/oWPp7VP.png)

After using the threshold tool, you can change the white or black color into whatever color you want using the Bucket Fill Tool. You should also click on the little "eye" above your unmodified backup layers, so that they are no longer visible:

![](https://i.imgur.com/LX71Lpf.png)

Now, save you new mask as a ".png" image: 

![](https://i.imgur.com/QrwOyCO.png)


## **Step 3:** 

Examine your mask in another image viewing program for any colored pixels that should not belong. When working with more regions than 2, this step is crucial for preventing [unwanted DeepDream like effects](https://github.com/martinbenson/deep-photo-styletransfer/wiki/Mask-Creation-Errors): 

![](https://i.imgur.com/iVLaL6f.png)

Zooming in on larger images can help find bad pixel colors that you can't normally see: 

![](https://i.imgur.com/NujhCer.png)

Make sure to fix any incorrect colors before using the mask.

If you wish to download and use the mask I created in this guide, you can find it here: https://i.imgur.com/m6lKbgE.png

![](https://i.imgur.com/m6lKbgE.png)


## **Step 4:**

Save your GIMP project so that you can come back to in the future if you want more mask regions. To create more mask regions, drag your original image into the layers tab, make your color layers invisible  and save the project again. Exit completely out of GIMP and then reload your GIMP project file: 

![](https://i.imgur.com/1yIgXRz.png)

Because you reloaded GIMP, the dots you placed in step 1 are now gone. So you can open up the Interactive Foreground Extraction tool and start working with different regions. Because you have already created the two main regions, you may only need one of the two layers produced by the tool. Repeat step 2 with the new layer and color however you like. 

---