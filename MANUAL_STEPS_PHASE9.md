# Phase 9 — Manual Steps (Unity Editor)

## Overview

Phase 9 adds the VR interaction system: controller setup for UI and grabbing, pen & paper writing for Task 2, and standing-up detection for Tasks 1 & 3. The writing interaction is simplified — no real handwriting recognition, just pre-written lines that appear when the user "writes."

---

## Step 1: Add VRInteractionManager to GameManager

1. Select `GameManager` in the Hierarchy
2. Add Component > `VR Interaction Manager`
3. In the Inspector, wire the references:
   - **Ray Interactor** ← expand `XR Origin (VR)` > `Camera Offset` > `Right Controller` in the Hierarchy, and look for a child called `Ray Interactor` (or similar). Drag it here.
   - **Direct Interactor** ← find `Direct Interactor` under `Right Controller`. Drag it here.
   - **Left Controller** ← drag `Left Controller` from the Hierarchy
   - **Right Controller** ← drag `Right Controller` from the Hierarchy

**If there's no Ray Interactor child under Right Controller:**
1. Select `Right Controller` in the Hierarchy
2. Right-click > **Create Empty**, name it `RayInteractor`
3. Add Component > `XR Ray Interactor`
4. Add Component > `XR Interactor Line Visual` (draws the laser line)
5. Drag `RayInteractor` into the **Ray Interactor** slot on VRInteractionManager

---

## Step 2: Add StandUpDetector

1. Select `GameManager` in the Hierarchy
2. Add Component > `Stand Up Detector`
3. In the Inspector:
   - **VR Camera** ← drag `Main Camera` (found under `XR Origin (VR)` > `Camera Offset` > `Main Camera`)
   - **Standing Threshold:** `0.3` (user must rise 30cm above seated position)
   - **Confirmation Time:** `0.5` (must stay up for 0.5 seconds)
   - Leave **Baseline Set** unchecked — it gets set at runtime

---

## Step 3: Create the Pen Object (Inside RoundTableArrangement)

1. In the Hierarchy, expand `RoundTableArrangement`
   - **Enable it temporarily** (check the checkbox) so you can see the Scene view
2. Right-click `RoundTableArrangement` > **3D Object > Cylinder**
3. Rename it to `Pen`
4. Configure the **Transform** to look like a pen:
   - **Position:** On the table surface near the user's seat
   - **Rotation:** X: `90` (lay it on its side)
   - **Scale:** X: `0.01`, Y: `0.08`, Z: `0.01` (thin and long like a pen)
5. Change the **color** to look like a pen:
   - In the Inspector, find **Mesh Renderer > Materials > Element 0**
   - Click the material, then change **Albedo/Base Color** to dark blue or black
   - Or: right-click in Project window > **Create > Material**, name it `PenMaterial`, set color to dark blue, drag it onto the Pen
6. Add these components to `Pen`:
   - `Pen Interactable`
   - `XR Grab Interactable` (from XR Interaction Toolkit — lets user grab with controller)
   - `Rigidbody` — check **Is Kinematic** (so it doesn't fall through the table)
   - `Box Collider` (should already exist from the Cylinder — if not, add one)

---

## Step 4: Create the Paper/Notepad Object (Inside RoundTableArrangement)

1. Right-click `RoundTableArrangement` > **3D Object > Quad**
2. Rename it to `Paper`
3. Configure the **Transform**:
   - **Position:** On the table in front of the user's seat, flat
   - **Rotation:** X: `90` (lay flat on table)
   - **Scale:** X: `0.2`, Y: `0.15`, Z: `1` (A5 paper size approximately)
4. Change the **color** to white:
   - Set the material color to white (or very light cream)
5. Add **Tag**: Select `Paper` in Inspector, click the **Tag** dropdown > **Add Tag** > type `Paper` > Save. Then select the Paper object again and set its Tag to `Paper`.
6. Add these components:
   - `Paper Writing Feedback`
   - `Box Collider` — check **Is Trigger** (so the pen detects contact without physical collision)
     - Set the collider **Size** to roughly match the paper: X: `1`, Y: `1`, Z: `0.1`

---

## Step 5: Create Writing Lines on the Paper

These are text lines that appear one by one to simulate writing.

1. Right-click `Paper` > **UI > Canvas** (this creates a child Canvas)
2. Select the new Canvas, set:
   - **Render Mode:** `World Space`
   - **RectTransform Width:** `200`, **Height:** `150`
   - **Scale:** `0.001, 0.001, 0.001`
   - Position it just slightly above the Paper surface
3. Inside the Canvas, create 3 text lines:
   - Right-click Canvas > **UI > Text**, rename to `Line1`
     - **Text:** `• Social media affects communication`
     - **Font Size:** `14`, **Color:** Dark blue
     - **RectTransform:** position near the top of the paper
   - Duplicate `Line1` (Ctrl/Cmd+D), rename to `Line2`
     - **Text:** `• Both positive and negative impacts`
     - Position below Line1
   - Duplicate again, rename to `Line3`
     - **Text:** `• Key point: digital wellness balance`
     - Position below Line2
4. Select `Paper`, in the **Paper Writing Feedback** component:
   - **Writing Lines** list size: `3`
   - Element 0 ← drag `Line1`
   - Element 1 ← drag `Line2`
   - Element 2 ← drag `Line3`
   - **Line Reveal Interval:** `2` (seconds between each line appearing)

---

## Step 6: Wire the Pen to the Paper

1. Select `Pen` in the Hierarchy
2. In the **Pen Interactable** component:
   - **Paper Feedback** ← drag `Paper` (the object with PaperWritingFeedback)

---

## Step 7: Disable RoundTableArrangement Again

1. Select `RoundTableArrangement` in the Hierarchy
2. **Uncheck** the checkbox to disable it
3. It will be enabled automatically during Task 2 by the SceneArrangementManager

---

## Step 8: StandUpDetector Calibration (Automatic — No Manual Work)

The `OnboardingManager` now automatically calls `StandUpDetector.CalibrateSeatedHeight()` when the user presses Start. This captures the user's seated head height as the baseline. No manual setup needed.

**Note:** Standing up is optional for the scenario to work. The tasks proceed based on speech detection, not standing. Standing is just logged as additional biometric data.

---

## Step 9: Test Interactions in Editor

### Testing without VR headset:
- **Writing:** During Task 2, the writing lines won't auto-trigger without a VR controller. To test, while in Play mode:
  1. Select `Pen` in the Hierarchy
  2. In the Inspector, find **Pen Interactable**
  3. Click the three dots (**⋮**) next to `Simulate Writing` and choose **Invoke** — or just check that the Paper lines are hidden at start and visible when PaperWritingFeedback.StartWriting() runs

### Testing with VR headset:
1. User grabs pen with controller trigger
2. Moves pen to paper surface
3. Lines appear one by one on the paper
4. Stand up → event is logged

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | VRInteractionManager added to GameManager with controller references | [ ] |
| 2 | StandUpDetector added to GameManager with VR Camera reference | [ ] |
| 3 | Pen object created (Cylinder) with PenInteractable + XR Grab Interactable | [ ] |
| 4 | Paper object created (Quad) with PaperWritingFeedback + trigger collider | [ ] |
| 5 | 3 writing text lines created on Paper and assigned to PaperWritingFeedback | [ ] |
| 6 | Pen wired to Paper in PenInteractable | [ ] |
| 7 | "Paper" tag created and assigned to Paper object | [ ] |
| 8 | RoundTableArrangement disabled after setup | [ ] |
