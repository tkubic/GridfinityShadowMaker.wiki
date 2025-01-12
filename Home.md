# Welcome to the GridfinityShadowMaker Wiki!

Here, we can dive into greater detail of each portion of the project.

## Table of Contents
- [Overview](#overview)
- [The Workflow](#the-workflow)
  - [Taking an Image](#taking-an-image)
  - [Creating the DXF Drawing File](#creating-the-dxf-drawing-file)
  - [Creating the 3D Model and Exporting for 3D Printing](#creating-the-3d-model-and-exporting-for-3d-printing)
  - [Slicing](#slicing)
  - [Printing](#printing)

## Overview

Shadow boarding originated from a concept called **5S** that is used in lean manufacturing. 5S stands for **Sort, Set in order, Shine, Standardize, and Sustain**. Shadow boarding grew in popularity in the aerospace industry due to a significant threat of **Foreign Object Damage (FOD)**.

Traditional manufacturing techniques of shadow boards include cutting foam yourself or taking photos and using an external service to manufacture them for you. Cutting the foam yourself is extremely time-consuming and requires a great deal of skill; otherwise, it looks terrible. Over time, foam wears down and creates FOD concerns. Due to the effort put into originally creating them, I've seen many people just live with it.

When using external services, they often sell you very expensive equipment for taking photos, and then you use their proprietary software to create your layout, or you pay them to do it for you. This option is often very costly, and the turnaround time takes months. If there are any mistakes, it takes more months to correct.

Utilizing 3D printing, you can create low-cost shadow boards that have a one-day turnaround time, and if they ever show signs of wearing out, just print a new one. Coupling this with Gridfinity, you can create a modular system that can change as your processes evolve.

Simple PLA has stood up to the chemicals I have seen in my manufacturing environments. If PLA doesn't work for you, the great thing is 3D printers can print in many different materials to suit your needs.

## The Workflow

### Taking an Image
It all starts with the image. The better the image, the easier the rest of the steps will be. The light board is used to make the tools cast the best shadow and give the greatest **contrast**. The 2" diameter token is used as a scale.

The program works by taking color photos, converting them to greyscale, then converting them to binary (black and white) images. It then dilates the image to give the offset for clearance, traces the border, and exports that trace as a DXF. When using the program, it asks for the **threshold** value because it wants to know where on the greyscale values from 0-255 it should convert to black or white. The better the **contrast**, the more accurate your drawing will be.

**Photo Editing:**
- **Touchups:** Utilize an image editing software to touch up spots you would like cut out in black, and clean up noise that you don't want traced in white. Any tablet with a stylus works well for editing images.
  - Note: Using this method, you may be able to get away without a light board and take photos of tools on a white sheet of paper.
- **Cropping:** Be sure to crop the borders of the image to ensure the entire background is white.

For more information about taking and editing photos see the [Images Wiki Page](https://github.com/tkubic/GridfinityShadowMaker/wiki/Images)

### Creating the DXF Drawing File
When using the Picture to DXF program, click "Process image" and then select your photo. Input a threshold value that works for your lighting condition; some experimentation will be needed here. A value of 145-160 is good for images taken on a light board.

Next, set the offset value you would like in inches. This gives clearance for the tool. 0.05-0.1 inches works well for most applications. Set the token size. You can theoretically use any token size, but if you print the token in the STL folder, it is 2.0 inches. This scales the rest of the drawing.

Once the popup comes up and asks, "Are the results good?", you are looking for a clean photo that shows just your tools and the token in white. The program is going to outline everything seen here, and if there is any noise, it will create problems in your drawing. If there is noise, click "No" and try another threshold value. If you can't get anything to work, go back to the Photo Editing section and see Touchups.

After selecting "Yes," the program will do its magic and automatically place a DXF in the DXF folder and copy the file path to your clipboard. Use this to copy into OpenSCAD.

### Creating the 3D Model and Exporting for 3D Printing
The DXF to STL OpenSCAD file simplifies creating the Gridfinity 3D model, but you can use any program you wish. Fusion 360 has a good plugin for creating Gridfinity models. For complex shadow boards with variable cut depths, OpenSCAD may not be the best option.

After opening OpenSCAD, you will make modifications in the Customizer, which is shown on the right (click Window --> Unhide Customizer if not shown).

The first step is entering your DXF file path. Either enter the file path manually or paste in the file path from Creating the DXF Drawing File. Relative file paths work, so DXF/<filename> works.

Next, move the DXF position if needed, adjust your gridx, gridy, and gridz units to suit the size of the shadow board you are creating. Once set, it should look like a shadow board. Fine-tune other options, such as Finger Slot Options, to grab the tools and don't forget your cut depth. You may have to go find your tools again to measure how thick they are and how far you want them to sit into the board.

### Slicing
There is a lot of slicing software out there. The preference here is to use something that can manage multiple colors; we will refer to Bambu Studio capabilities here:
I print with a 0.6mm nozzle at 25-30 mm³/s flow rates. I find that 2 walls, 3-4 top layers, and 15% gyroid infill with no supports or brims work very well.

For very large prints, cut them and use a dovetail. Pay attention to the bottom to not make any surfaces too small that you have adhesion problems; adjust the dovetail as needed.

Add text if desired. Arial Rounded MT Bold works well with printing with a height of 15-20mm.

Standard colors typically used are black for the body, red for the cutout, and white for the text. In Bambu Studio, use color painting to fill the cutouts and then use height range to make the text and top lip white.

### Printing
Everything should be pretty straightforward here. If using Bambu printers, then load up the AMS and let 'er rip!
