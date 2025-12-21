# Gridfinity Shadow Maker Wiki

## Purpose & Audience

**Gridfinity Shadow Maker (GSM)** is a fast, flexible way to create **production-ready Gridfinity shadow boards** using only a camera and a 3D printer.

This tool was designed specifically for:
- Manufacturing environments
- 5S and tool-control programs
- Sites that need speed, flexibility, and low cost

You do **not** need CAD experience.  
If you can take a good photo and move shapes on a canvas, you can succeed.

This wiki is written so:
- A **manufacturing tech or intern** can succeed on Day 1
- A **Continuous Improvement Specialist** can become the local expert
- Sites can deploy GSM **without the creator being present**

---

## Day-1 Success Goal

**Success on Day 1 = starting your first print within 30 minutes.**

It does *not* need to be perfect.  
It *does* need to fit and be usable.

Perfection comes later. Speed comes first.

---

## Quick Start (30-Minute Path)

### Step 1 — Take the Photo (Most Important Step)
- Place the tool on a **light tracer board**
- Include the **scaling token**
- Camera **far away**, zoom in (do NOT take close-up photos)
- Camera **square and centered**

> ⚠️ If the tool doesn’t fit later, this step is almost always the reason.

### Step 2 — Clean the Image
- Crop so the background is white
- Mask or brush out unwanted areas
- Save

### Step 3 — Trace the Tool
- Adjust threshold until the outline is solid
- Transfer the trace to the canvas
- Use default tolerance (**0.1 in**) unless you know why not to

### Step 4 — Lay Out the Board
- Position the tool
- Add finger slots or text if needed
- Set cut depth

### Step 5 — Generate & Print
- Generate STL
- Color in slicer
- Start the print

---

## Workflow Overview

**Capture → Edit → Trace → Layout → Generate → Print**

Each tab in the UI represents one step. Work left to right.

---

## 1) Photo & Tracing Guide

### Why Images Matter
If the image is bad, the model will be bad — every time.

The most common failure mode is:
"Everything looked right, but the tool didn’t fit."

This is almost always caused by **perspective distortion** or **poor contrast**.

### Required Setup
- **Light tracer board:** Strongly recommended
- **Scaling token:** Must be visible in every photo

### Camera Setup
**Do this:**
- Camera far away
- Use zoom
- Tool centered
- Camera perpendicular

**Do NOT do this:**
- Close-up photos
- Angled shots
- Handheld skewed images

### Tall / Long Tools
- Align near camera center
- Camera far back
- Calibration only needed for very long tools

### Tracing Defaults
- Tolerance: **0.1 in**
- Closed outlines matter more than perfect edges

---

## 2) Canvas & Layout

### Shape Types
- Rectangle
- Circle / Oval
- Text
- DXF

### Board Size Standard
- **5×6** or **6×6** Gridfinity units
- Modular boards are preferred

### Key Controls
- Arrow keys: move 1 mm
- Shift + Arrow: move 0.1 mm
- Ctrl + Arrow: rotate 1°
- Ctrl + C / V: copy / paste
- Delete: remove shape

---

## 3) Printing & Materials

### Recommended Printer
- **Bambu Labs P2S**

### Materials
- PLA (default)
- 68D TPU (high-use / heavy tools)

### Color Standard
- Base: Matte black
- Cuts/Text: Matte red & white
- Status: PLA Basic green

Sites should remain consistent.

---

## Common Problems

### Tool Doesn’t Fit
Cause: Image distortion  
Fix: Retake photo (distance + zoom + tracer board)

### Took Too Long
Cause: Over-perfection  
Fix: Aim for usable first

---

## Why GSM Exists

External shadow boards are:
- Expensive
- Slow
- Inflexible

GSM allows teams to design, print, and revise in **hours instead of months**.
