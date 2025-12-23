# Taking an Image (Critical Deep Dive)

> **If a tool does not fit in the finished shadow board, the image is almost always the reason.**

This page is a **deep dive** into image capture — the single most important step in Gridfinity Shadow Maker.

If you are new, start with the **Home** page first.  
This page exists to explain *why* image quality matters and how to get it right **every time**, especially in production environments.

![Example of a proper capture image using a light board and correct camera distance](images/Pin%20Vise%20Large.jpg)

*Example of a clean, high-contrast photo taken on a light board with correct camera distance and alignment.  
This is the quality standard to aim for.*
---

## Why Image Quality Matters

Gridfinity Shadow Maker does exactly what it is told to do.

- The **trace** comes from the image  
- The **scale** comes from the token  
- The **final fit** comes from geometry extracted from that photo  

Images that *look fine* to the eye can still fail due to:
- Perspective distortion  
- Poor contrast  
- Reflections  
- Low resolution  

Fixing these problems **after tracing is slow and unreliable**.  
Fixing them at image capture takes seconds.

---

## ⚠️ Critical Reality Check

> **If the tool doesn’t fit:**  
> • The software is almost never the problem  
> • The tolerance is almost never the problem  
> • The printer is almost never the problem  
>
> **The image is the problem.**

This page exists so you don’t have to learn that the hard way.

---

## Required Items in Every Photo

### Scaling Token (Non-Negotiable)

- Use the token provided in the `CAD` folder at the repo root
- Must be visible and unobstructed in **every image**
- All dimensions are derived from this reference

![Proper photo with Token](images/0-token.png)

---

### The Light Board (Strongly Recommended)

#### Why a Light Board Matters
- Eliminates shadows
- Produces hard, high-contrast edges
- Makes thresholding fast and reliable

Good images often require **zero post-processing**.

> ⚠️ **Critical Mistake:**  
> Trying to "make it work" without a light board in production use.

📸 **PHOTO:** Scaling token comparison

<table>
  <tr>
    <th>❌ No Light Board</th>
    <th>✅ Light Board</th>
  </tr>
  <tr>
    <td><img src="images/1-token.jpg" width="300"></td>
    <td><img src="images/2-token.jpg" width="300"></td>
  </tr>
</table>


---

## Camera Setup (The #1 Source of Fit Issues)

### The Most Common Failure Mode

> **Taking the photo too close to the tool.**

Close-up photos introduce **perspective distortion**, which is often invisible until printing.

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

### Correct Method (Always Do This)

- Move the camera **farther away**
- Use **zoom** to fill the frame
- Keep the camera **perpendicular**
- Keep the tool **centered**

> ⚠️ **Critical Mistake:**  
> Filling the frame by moving the camera closer instead of zooming.

---

### Why This Happens

Perspective distortion stretches geometry near the edges of the image.  
GSM traces exactly what it sees — including distortion.

This is not a bug.  
This is basic optics.

---

## Support-Deflection Checklist

If a tool does not fit:

1. Light board used?
2. Camera far away + zoom?
3. Tool centered?
4. Token visible?

If any answer is **no**, retake the image.
