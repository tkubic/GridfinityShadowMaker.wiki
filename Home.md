# Gridfinity Shadow Maker Wiki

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

![Complete Drawer](images/complete%20drawer.jpg)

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

![GSM Workflow Tabs](images/Workflow-Overview.png)

---

## Quick Start (30-Minute Path)

### Step 1 — Take the Photo (MOST IMPORTANT)
- Use a **light tracer board**
- Include the **scaling token**
- Keep the camera **far away and zoom in** (do NOT take close-up photos)
- Keep the camera **square and centered**

> ⚠️ If the tool doesn’t fit later, this step is almost always the reason.

✅ **Required reading (this prevents 80% of problems):**  
[**Taking an Image (Critical Deep Dive)**](../Taking-an-Image:-Critical-Deep-Dive)

📸 **PHOTO:** Perspective distortion example
<table>
  <tr>
    <th>❌ Too Close (Distorted)</th>
    <th>✅ Far Away + Zoom</th>
  </tr>
  <tr>
    <td><img src="images/1-perspective.jpg" width="300"></td>
    <td><img src="images/2-perspective.jpg" width="300"></td>
  </tr>
</table>

---

### Step 2 — Clean the Image
- Crop so the background is white
- Mask or brush out unwanted areas
- Save

📸 **PHOTO:** Raw vs Cleaned Photo
<table>
  <tr>
    <th>❌ Raw Photo (not cropped, not touched up)</th>
    <th>✅ Cropped and cleaned</th>
  </tr>
  <tr>
    <td><img src="images/12-example adjustable wrench 1 (1).JPEG" width="300"></td>
    <td><img src="images/13-example adjustable wrench 1 (2).JPEG" width="300"></td>
  </tr>
</table>


---

### Step 3 — Trace the Tool
- Adjust threshold until the outline is solid
- Transfer the trace to the canvas
- Use default tolerance (**0.1 in**) unless you know why not to

📸 **PHOTO:** Poor Threshold Values

<table>
  <tr>
    <th>❌ Threshold too low, Offset too low</th>
    <th>✅ Increased Threshold, Increased Offset</th>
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

![2D canvas with tool outline, text, and finger slot](images/canvas.png)

---

### Step 5 — Generate the 3D Model
- Generate STL
- Preview to assure you got what you intended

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
- Maximum Size: **5×6** Gridfinity units
- Modular boards are preferred (avoid giant “one-board-per-drawer” thinking)

---

### Printer standard
 - **Bambu Labs P2S** (recommended)
   - **Reasons:** Reliability; readily available replacement parts; ease of use (color touchscreen); affordable cost and generally quick to acquire.
   - **Build-plate guidance:** Bigger is not always better — prefer multiple smaller printers over one very large machine. Think modular boards and many printers rather than one oversized print bed.

---

### Materials
- **PLA** (default)
- **68D TPU** (high-use / heavy tools)

📸 **IMAGE PLACEHOLDER:**  
Same tool printed in PLA vs TPU.

---

### Color standard
- Base: **matte black**
- Cuts/Text: **matte red & white**
- Status cue: **PLA Basic green** (go/no-go)

Factories should remain consistent. If colors vary, they should vary **by factory**, not by person.

---

## Common Problems (Quick Diagnosis)

### Tool Doesn’t Fit
Cause: Image distortion (distance, tilt, poor contrast)  
Fix: Re-take photo (distance + zoom + light board)

👉 See: [**Taking an Image (Critical Deep Dive)**](../Taking-an-Image:-Critical-Deep-Dive)


---


## Why GSM Exists

External shadow boards are:
- Expensive
- Slow (weeks of lead time)
- Inflexible when tools change

GSM allows teams to design, print, and revise in **hours instead of months**, directly at the factory.
