---

Load your image into GIMP: 

![](https://i.imgur.com/s96ODfl.png)

Create a new layer using the default options:

![](https://i.imgur.com/0IFtwBr.png)

Make sure this new layer is on top of the layer with your picture. Then "lock" the picture layer so that a little chain appears beside it. Now make sure you have the newly create and empty layer selected only:

![](https://i.imgur.com/Nl4VN2j.png)

Navigate to the object/part of the image you wish to make into it's own mask region:

![](https://i.imgur.com/uzTJJZR.png)

Next, select the Intelligent Scissors Tool through the GIMP menus. The tool is located at: `Tools → Selection Tools → Intelligent Scissors`. Once you have done this, you are ready to start placing the dots, which are connected by lines. Make sure to click on the "edge" of your object while placing the dots, so that the lines will intelligently follow the edge and not randomly follow other things. Make you connect the end of your chain of dots, back onto the first dot:  

![](https://i.imgur.com/PTdHp6k.png)

If the lines did not follow the object correctly in some areas, then click on the lines in those areas to create new dots, and then drag those dots into place. Be extremely careful not to click on the inside of your "shape".

![](https://i.imgur.com/gkJyDNC.png)

When you are satisfied with the lines, click on the inside to fully select the target region. Be warned that you can not undo this step. So if you messed up the line and dot placement, then you will have to restart by replacing them again.

![](https://i.imgur.com/z7kUJgh.png)

Now, while the area is still selected, fill the area with whatever color you like using: `Edit → Fill with FG Color`.

![](https://i.imgur.com/1jxyg1o.png)

Click the little "eye" on the locked layer with the original image to remove the original image from view, so that you can see your collection more clearly: 

![](https://i.imgur.com/QZzOmqO.png)

Then deselect the colored area. Look for any issues like color, or transparent pixels: 

![](https://i.imgur.com/UUTgpX2.png) 

Now, navigate to the Threshold Alpha tool, located at: `Layer → Transparency → Threshold Alpha`:

![](https://i.imgur.com/XaVAWXl.png)

Either use the slider, or change the number value to `0`, then select "Ok". This is because we don't want any transparency in our mask image.: 

![](https://i.imgur.com/AajGsZd.png)


You may need to use the Color Threshold tool after removing the transparent pixels, to correct the colors so that you can easily replace them with whatever color you like. 


You can now save this mask object as it's own `.png` image for later use:

![](https://i.imgur.com/RJ9LANw.png)


You can then drag the `.png` image featuring only the 1 mask region and a transparent background, into another GIMP mask project file that is using the same original image. Make sure to adjust the layer order so that your new mask region is visible: 

![](https://i.imgur.com/jEZ6LNZ.png) 

Once you've colored each layer's region(s) to your liking, then you can save your image as a new mask image:

![](https://i.imgur.com/QAOyLCW.png)

---