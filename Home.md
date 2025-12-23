# Gridfinity Shadow Maker Wiki

## 📸 Screenshots & Demo

Below is a short demo video showing the complete Gridfinity Shadow Maker workflow from photo capture to print.

[![Watch the Gridfinity Shadow Maker demo](https://img.youtube.com/vi/Aso7XpVL_yk/maxresdefault.jpg)](https://youtu.be/Aso7XpVL_yk)

<table align="center">
  <tr>
    <td align="center">
      <img src="images/2%20Trace%20Object.png" width="420" alt="Trace Object">
      <br><sub>Trace Object — capture and prepare the tool image</sub>
    </td>
    <td align="center">
      <img src="images/3%202D%20Canvas.png" width="420" alt="2D Canvas">
      <br><sub>2D Canvas — arrange tools, text, and cutouts</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="images/4%203D%20Viewer.png" width="420" alt="3D Viewer">
      <br><sub>3D Viewer — preview the finished shadow board</sub>
    </td>
    <td align="center">
      <img src="images/5%20orcastudio%20example.png" width="420" alt="OrcaSlicer example">
      <br><sub>Slicer — apply color and prepare for printing</sub>
    </td>
  </tr>
</table>

---

## Purpose & Audience

**Gridfinity Shadow Maker (GSM)** is a fast, flexible way to create **production-ready Gridfinity shadow boards** using only a camera, a 3D printer, and an inexpensive light trace board.

This tool was designed specifically for:
- Manufacturing environments
- 5S and tool-control programs
- Factories that need speed, flexibility, low cost, and a higher quality product

You do **not** need CAD experience.  
If you can take a good photo and move shapes on a canvas, you can succeed.

This wiki is written so:
- A **manufacturing tech or intern** can succeed on Day 1
- A **Continuous Improvement Specialist** can become the local expert
- Factories can deploy GSM **without the creator being present**

![Completed drawer with installed shadow boards](images/complete%20drawer.jpg)

---

## Day-1 Success Goal

**Success on Day 1 = starting your first print within 30 minutes.**

It does *not* need to be perfect.  
It *does* need to fit and be usable.

Perfection comes later. Speed comes first.

---

## Workflow Overview

**Capture → Edit → Trace → Layout → Generate → Print**

Each tab in the UI represents one step. Work left to right.

![Workflow overview showing GSM tabs](images/Workflow-Overview.png)

---

## Quick Start (30-Minute Path)

### Step 1 — Take the Photo (MOST IMPORTANT)
- Use a **light tracer board**
- Include the **scaling token**
- Keep the camera **far away and zoom in** (do NOT take close-up photos)
- Keep the camera **square and centered**

> ⚠️ If the tool doesn’t fit later, this step is almost always the reason.

✅ **Required reading (this prevents 80% of problems):**  
[**Taking an Image (Critical Deep Dive)**](./Taking-an-Image-Deep-Dive)

📸 **PHOTO:** Perspective distortion comparison
<table>
  <tr>
    <th>❌ Too Close (Distorted)</th>
    <th>✅ Far Away + Zoom</th>
  </tr>
  <tr>
    <td><img src="images/1-perspective.jpg" width="420"></td>
    <td><img src="images/2-perspective.jpg" width="420"></td>
  </tr>
</table>

---

### Step 2 — Clean the Image
- Crop so the background is white
- Mask or brush out unwanted areas
- Save

📸 **PHOTO:** Raw vs cleaned image
<table>
  <tr>
    <th>❌ Raw photo</th>
    <th>✅ Cropped and cleaned</th>
  </tr>
  <tr>
    <td><img src="images/12-example adjustable wrench 1 (1).JPEG" width="420"></td>
    <td><img src="images/13-example adjustable wrench 1 (2).JPEG" width="420"></td>
  </tr>
</table>

---

### Step 3 — Trace the Tool
- Adjust threshold until the outline is solid
- Transfer the trace to the canvas
- Use default tolerance (**0.1 in**) unless you know why not to

📸 **PHOTO:** Threshold and offset tuning
<table>
  <tr>
    <th>❌ Threshold too low / Offset too small</th>
    <th>✅ Increased threshold and offset</th>
  </tr>
  <tr>
    <td><img src="images/3-hard-traced-offset.png" width="300"></td>
    <td><img src="images/5-hard-offset-thresh.png" width="300"></td>
  </tr>
</table>

---

### Step 4 — Lay Out the Board
- Position the tool
- Add finger slots or text if needed
- Set cut depth

![2D canvas showing tool outline, text, and finger slot](images/canvas.png)

---

### Step 5 — Generate the 3D Model
- Generate STL
- Preview to ensure the result matches intent

![3D viewer showing finished shadow board](images/stl%20render.png)

---

### Step 6 — Slice & Print
- Color in slicer
- Start the print

![Slicer view with color-painted outline and text](images/slicer-file.png)

---

## Board & Printing Standards (Recommended)

These standards reduce rework and keep factories consistent.

### Board size
- Maximum size: **5×6** Gridfinity units
- Modular boards are preferred (avoid one large board per drawer)

---

### Printer standard
- **Bambu Labs P2S** (recommended)  
  - Reliable, easy to support, and quick to deploy  
  - Prefer multiple smaller printers over one oversized machine

---

### Materials
- **PLA** (default)
- **68D TPU** (high-use / heavy tools)

📸 **PHOTO:** Same tool printed in PLA vs TPU (durability comparison)

---

### Color standard
- Base: **matte black**
- Cuts/Text: **matte red & white**
- Status cue: **PLA Basic green** (go / no-go)

Factories should remain consistent. If colors vary, they should vary **by factory**, not by person.

---

## Common Problems (Quick Diagnosis)

### Tool Doesn’t Fit
Cause: Image distortion (distance, tilt, poor contrast)  
Fix: Re-take photo (distance + zoom + light board)

👉 See: [**Taking an Image (Critical Deep Dive)**](./Taking-an-Image-Deep-Dive)

---

## Why GSM Exists

External shadow boards are:
- Expensive
- Slow (weeks of lead time)
- Inflexible when tools change

GSM allows teams to design, print, and revise in **hours instead of months**, directly at the factory.
