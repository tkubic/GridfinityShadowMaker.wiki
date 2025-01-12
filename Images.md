# Taking an Image

In this guide, we will dive deeper into what it takes to capture high-quality images and post-process them for the shadow board project.

## Table of Contents
1. [The Light Board](#the-light-board)
2. [Item Setup and Image Capture](#item-setup-and-image-capture)
3. [Post Processing](#post-processing)

## The Light Board

The purpose of a light board is to capture an accurate outline of the part with minimal post-processing. Good images result in zero post-processing, streamlining the process towards the target of a 5-15 minute shadow board.

Light boards can be made very cheaply. The best solution so far is to use a flat panel light typically found in a drop ceiling. For the setup below, we used a 2'x2' Flat Panel Light from Menards (SKU 3482226). However, almost any flat panel light setup should work. These work well because the plastic sheet is a diffuser, and the light is even across the tile.

<div style="display: flex; justify-content: space-around;">
  <img src="https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/Light%20Panel.JPEG?raw=true" alt="Light Panel" height="300px">
  <img src="https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/Light%20Panel%20Setup.JPEG?raw=true" alt="Light Panel Setup" height="300px">
</div>

Unfortunately, this setup is not plug-and-play. After purchasing the light panel, you will need to wire in a switch and cord to plug it in. For the switch, I used a simple light switch, junction box, and switch cover. For the extension cord, I purchased an extension cord and chopped off one end to wire into the switch.

For a true plug-and-play solution, you can experiment with tracing light boxes used for copying drawings. Let me know if you have success with this, and I will include it here.

## Item Setup and Image Capture

After you have your light board, you are ready to place your items and start taking pictures. For the most part, this is as simple as placing your item down, positioning the token in the image, and snapping a photo. However, there are a few tips below to help if you run into problems.

### Item Position

Be mindful of how you layout your items. Attention to detail here will allow minimal post-processing.

**Minimizing Wasted Space:** Arrange the items off the light board first to fit into the Gridfinity 42mm spacing with minimal wasted space.

**Item Orientation:** Try to orient your items correctly. As you can see below, one item is rotated slightly. Fixing this later will take more steps than adding some tape to keep it from rolling now.

**Reflections:** Metal and especially chrome items reflect light. The photo below may not run well through our program because of the soft edges. We will either have to post-process the image or make it less reflective using something like masking tape now to obtain crisp edges that have a high contrast with the background.

![Ratchet](https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/Ratchet%202.JPEG?raw=true)

As an example of a bad photo, see the cutters below. This image has a lot of problems that make the workflow very difficult:

![Bad Photo](https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/bad%20photo.JPEG?raw=true)

This image has the following major flaws:
- Poor image resolution
- Poor contrast; the orange doesn't contrast well with the background when converting to greyscale

In contrast, the following image will require no post-processing:

![Good Photo - Wrenches](https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/good%20photo%20wrenches.JPEG?raw=true)

This image has:
- Excellent contrast
- Good resolution
- Good or good enough item orientation
- No reflections (these are black oxide wrenches, not chrome)

## Post Processing

Due to the nature of some items, post-processing is required.

### Types of Common Post Processing:
- **Cropping and Rotating:** Crop the borders to only show the background.
- **Coloring:** Color in areas of low contrast or areas that you want cut out.

**Example: Adjustable Wrench Raw Image** 
<div style="display: flex; justify-content: space-around;"> 
  <img src="https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/example%20adjustable%20wrench%201.JPEG?raw=true" alt="Adjustable Wrench Raw Image" width="45%"> 
  <img src="https://github.com/tkubic/GridfinityShadowMaker/blob/main/wiki/example%20adjustable%20wrench%202.JPEG?raw=true" alt="Adjustable Wrench Post Processing" width="45%"> 
</div>

Notice in the second photo that a few areas were colored in to give the shadow board more flexibility. Since this is an adjustable wrench, users may not always replace it in the same orientation as they pulled it out. So, the image was taken at the max opening, and the entire stroke was colored in to allow it to be placed back in any orientation.
