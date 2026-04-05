# VR Simulation Setup — Testing Without a Quest Headset

## Why Meta XR Simulator Doesn't Work

The Meta XR Simulator app does not reliably connect to Unity on **macOS**. It's primarily designed for Windows. You will keep getting "Failed to load openxr runtime loader" no matter what you try.

**The solution:** Use **Mock HMD** + **XR Device Simulator** — both are already installed in your project. This combo lets you simulate a full VR headset with head movement and controller input using your keyboard and mouse.

---

## Step 1: Enable Mock HMD (Fake VR Headset)

Mock HMD tells Unity "there's a headset connected" even though there isn't one. This fixes the "Failed to load openxr runtime loader" error.

1. Go to **Edit > Project Settings > XR Plug-in Management**
2. Click the **PC, Mac & Linux Standalone tab** (desktop/monitor icon)
3. **Check** `Unity Mock HMD`
4. **Uncheck** `OpenXR` (to avoid conflicts — Mock HMD replaces it for testing)
5. Close Project Settings

---

## Step 2: Add XR Device Simulator to the Scene

The XR Device Simulator gives you keyboard + mouse controls to simulate head movement and VR controllers. It's already downloaded in your project — you just need to add it to the scene.

1. In the **Project** panel (bottom of Unity), navigate to:
   `Assets > Samples > XR Interaction Toolkit > 3.1.1 > XR Device Simulator > XRDeviceSimulator`
2. Find the prefab called **`XR Device Simulator`** (it has a blue cube icon)
3. **Drag it** from the Project panel into the **Hierarchy** panel (left side)
4. It should now appear in the Hierarchy as `XR Device Simulator`

**That's it — no other configuration needed.**

---

## Step 3: Press Play and Test

1. Press **Play** in Unity
2. You should see:
   - Your classroom scene in the **Game** view
   - A small **control guide overlay** at the bottom of the screen showing keyboard/mouse controls
   - The "Failed to load openxr runtime loader" error should be **gone**

---

## Step 4: How to Control the VR Simulation

Once in Play mode, use these controls:

### Head Movement (Looking Around):
- **Right-click + move mouse** — rotate your head (look around the classroom)
- **Right-click + WASD** — move head position (lean forward/back/left/right)

### Switch Between Head and Controllers:
- **Press `1`** — control the **Left Controller**
- **Press `2`** — control the **Right Controller**
- **Press `3`** — control the **Head (HMD)**
- (Check the on-screen overlay for the exact keys — they may vary)

### Controller Actions:
- While controlling a controller (`1` or `2`):
  - **Left-click** — simulate **Trigger** press (for pressing UI buttons)
  - **Right-click + mouse** — move/rotate the controller
  - **Middle-click** or **G key** — simulate **Grip** press (for grabbing the pen)

### Quick Test Steps:
1. Press Play
2. Look around with **right-click + mouse drag** to see the classroom
3. Find the **onboarding UI** — it should appear in front of you
4. Press `2` to control the right controller
5. Point at the **Start button** on the onboarding panel and **left-click** to press it
6. The scenario should start (Task 1 begins)

---

## Step 5: Testing Speech (Microphone)

The XR Device Simulator handles head and controllers, but speech detection uses your **Mac's real microphone**:

- When the audio spectrum appears (indicating you should speak), just **speak into your Mac's microphone**
- The `SpeechDetector` will pick up your voice through the Mac mic
- You don't need VR for this — it works the same in the Editor
- If your Mac asks for microphone permission, click **Allow**

---

## Troubleshooting

### "Failed to load openxr runtime loader" still appears:
- Make sure **Mock HMD** is checked in XR Plug-in Management (PC/Mac/Linux tab)
- Make sure **OpenXR** is **unchecked** on the same tab
- Stop and restart Play mode

### Scene is black or camera is in the wrong position:
- The XR Device Simulator takes over the camera. Use **right-click + mouse** to look around
- You might need to look down or around to find the classroom

### On-screen controls overlay is annoying:
- You can collapse or hide it by clicking the small arrow on the overlay
- Or select `XR Device Simulator` in the Hierarchy and uncheck `Show Controls` in the Inspector

### Controller can't reach UI buttons:
- Press `2` (right controller), then **right-click + move mouse** to aim the controller
- **Left-click** to press the button the controller is pointing at

### I want to go back to Meta XR Simulator later (on Windows or with Quest):
1. Remove or disable `XR Device Simulator` from the Hierarchy
2. Go to XR Plug-in Management (PC/Mac/Linux tab)
3. Uncheck `Unity Mock HMD`
4. Check `OpenXR`
5. For Quest Pro build: switch platform to Android in Build Settings

---

## Summary

| What | How |
|------|-----|
| Fake headset | Mock HMD (checked in XR Plug-in Management) |
| Head simulation | Right-click + mouse drag |
| Switch to controller | Press `1` (left) or `2` (right) |
| Press UI buttons | Left-click while controlling a controller |
| Grab objects (pen) | G key or middle-click while controlling a controller |
| Speech input | Speak into Mac microphone (works automatically) |
| Pause menu | Press Escape key |
