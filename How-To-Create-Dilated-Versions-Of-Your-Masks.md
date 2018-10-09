---

When using your masks, you may find that sometimes the "edges" between different regions may be interfering with your final output. To solve this issue, you can use the GIMP G'MIC Interactive Foreground Extraction tool. 

For this example, I am going to use [a mask that I created in a previous guide](https://github.com/martinbenson/deep-photo-styletransfer/wiki/How-To-Make-Image-Masks): 

![](https://i.imgur.com/uVxQSH7.png)

Looking at the mask compared to the image, we can see the boundary between the ice sheet and the water/ocean:

![](https://www.nasa.gov/sites/default/files/thumbnails/image/getz_photo_2016310_lrg.jpg)

For this guide, we want to make sure that only the ice sheet region will be transferred, and we don't want to use the ocean region. If you want to use the ocean region with a dilated mask, you will have to repeat the steps in this guide for the ocean region. The number of color regions and steps will depend on the number of regions in your mask image. 


---


Load your previously created mask image into GIMP: 

![](https://i.imgur.com/PFqjVAp.png)

Then navigate to the GIMP G'MIC Interactive Foreground Extraction tool:

![](https://i.imgur.com/MV81VQO.png)

Change the default value for the "dilations" to a negative number. I tend to put the slider all the way to the left: 

![](https://i.imgur.com/FFJo6QB.png)

Places your green dots on the color region you want to negatively dilate, and your red dots on the color region that you want to positively dilated. In this case, I want to make the ice sheet region to not have any trace of the water region, so I want to negatively dilate my light blue region: 

![](https://i.imgur.com/kWRjiGL.png)

Then press spacebar to see if you need to modify your dot placement (In my case, it worked perfectly so I don't need to make modifications):

![](https://i.imgur.com/0tStbG6.png)

After you are satisfied with your dot placement, press the "Enter" key: 

![](https://i.imgur.com/uYARMDL.png)

Now the light blue layer is sort of ruined, but we can easily fix that later on. Remove the visibility from this broken color region layer as we don't need to see it at the moment. One of the two newly created layers should have a border like line of the other region on it: 

![](https://i.imgur.com/fAVewga.png)

Color that border line to match the associated mask color region: 

![](https://i.imgur.com/duujj0c.png)

Now we can fix the light blue region. Create a new layer with the default values so that it remains the correct size: 

![](https://i.imgur.com/7Q9yVhQ.png)

Fill this new layer entirely with the color from the broken layer: 

![](https://i.imgur.com/LrmUd6T.png)

Then adjust the layer order so that the layer filled completely with an entire color, is under your positively dilated color region:

![](https://i.imgur.com/0Ut7u2M.png)

Now you can save your newly dilated mask: 

![](https://i.imgur.com/f3Gme0v.png)

The newly dilated mask from my example guide:

![](https://i.imgur.com/bQfJdg4.png)

---