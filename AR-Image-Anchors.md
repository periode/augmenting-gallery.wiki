# AR Image Anchors


=============================


Please take a look at the default setup in [ARImageTracker](https://github.com/periode/augmenting-gallery/blob/master/code/ARImageTracker.zip)

=============================


=============================


BELOW IS THE LEGACY VERSION FOR SPRING 2019

BELOW IS THE LEGACY VERSION FOR SPRING 2019

BELOW IS THE LEGACY VERSION FOR SPRING 2019

=============================




### Overall structure

The overall structure of the AR Image Anchor detection is as follows:

![AR Image Anchor Diagram](https://github.com/periode/augmenting-gallery/blob/master/resources/img/ARImage_Anchor.png)

************

### Steps

1. Import your image by dragging it into your assets folder.

2. Create a new **AR Reference Image** by clicking `Assets > Create > UnityARKitPlugin > ARReferenceImage`.

3. Set the name of the reference image, the texture (the image you imported in 1.) and the physical size to `1`.

4. Create a new **AR Reference Image Set** by clicking `Assets > Create > UnityARKitPlugin > ARReferenceImageSet`.

5. Name the `Resource Group Name`, and set the `size` of the reference images section, and drag the **AR Reference Image** that you created in (the one you created in 2.). You can create and add as many AR Reference Images as you want to a set.

6. In the Hierarchy, inside the `ARKit Holder`, click on the `ARCameraManager`. Drag the **AR Reference Image Set** inside the `Detection Images` field.

7. Inside the `ARImageGenerator` object, drag the **AR Reference Image** you want to detect into the `Reference Image`. Whenever this image is detected when you run the app, the prefab that you set in `Prefab To Generate` is going to be created.