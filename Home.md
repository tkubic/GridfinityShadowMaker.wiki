# Gridfinity Shadow Maker Wiki

## Purpose & Audience

Gridfinity Shadow Maker (GSM) is a fast, flexible way to create production-ready Gridfinity shadow boards using only a camera, a 3D printer, and an inexpensive light trace board.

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

---
## Quick Start (30-Minute Path)

### Step 1 — Take the Photo (MOST IMPORTANT)
- Use a **light tracer board**
- Include the **scaling token**
- Keep the camera **far away and zoom in** (do NOT take close-up photos)
- Keep the camera **square and centered**

> ⚠️ If the tool doesn’t fit later, this step is almost always the reason.

✅ **Required reading (this prevents 80% of problems):**  
[**Taking an Image (Critical Deep Dive)**](Taking-an-Image:-Critical-Deep-Dive)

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
- Preview to assure you got what you intended

### Step 6 — Generate & Print
- Color in slicer
- Start the print
---

## Board & Printing Standards (Recommended)

These standards reduce rework and keep factories consistent.

### Board size
- Maximum Size: **5×6** Gridfinity units
- Modular boards are preferred (avoid giant “one-board-per-drawer” thinking)

### Printer standard
- **Bambu Labs P2S** (recommended)

### Materials
- **PLA** (default)
- **68D TPU** (high-use / heavy tools)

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

👉 See: [**Taking an Image (Critical Deep Dive)**](Taking-an-Image:-Critical-Deep-Dive)

### Took Too Long
Cause: Over-perfection  
Fix: Aim for usable first, refine later

---

## Why GSM Exists

External shadow boards are:
- Expensive
- Slow (weeks of lead time)
- Inflexible when tools change

GSM allows teams to design, print, and revise in **hours instead of months**, directly at the factory.
