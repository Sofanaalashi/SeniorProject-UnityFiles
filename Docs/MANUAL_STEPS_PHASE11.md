# Phase 11 — Manual Steps (Unity Editor)

## Overview

Phase 11 is the final phase: Polish & Testing. It covers timing calibration, testing with the Meta XR Simulator, and optionally preparing the Android build for Quest Pro later.

**What's already done:**
- AndroidManifest.xml already has microphone, eye tracking, and heart rate permissions
- ScreenFader already uses `Time.unscaledDeltaTime` (works correctly when paused)
- The scenario is seated-only (no artificial locomotion — good for motion sickness)
- Fade transitions are already used between Tasks 1→2 and 2→3

**What's new:**
- `ScenarioTimingConfig.cs` — a ScriptableObject to centralize all timing values (created by Claude)
- Testing with Meta XR Simulator

**IMPORTANT — Platform Modes:**
- **For testing with Meta XR Simulator:** Unity must be on **PC, Mac & Linux Standalone** platform
- **For building to Quest Pro headset:** Unity must be on **Android** platform
- You can switch between them in **File > Build Settings**, but switching takes a few minutes
- **For now, stay on PC Standalone** so you can test with the Simulator

---

## Step 1: Switch Platform to PC Standalone (Required for Simulator)

If your Unity is currently set to Android (check the title bar — it will say "Android"), you need to switch back:

1. Go to **File > Build Settings**
2. Select **PC, Mac & Linux Standalone** on the left
3. Click **Switch Platform** (this may take a few minutes)
4. Wait until it finishes — the title bar should no longer say "Android"

**Why:** The Meta XR Simulator only works when Unity is on the PC Standalone platform. You cannot test with the Simulator while on Android.

---

## Step 2: Create the Timing Config Asset

This creates a single settings file where you can tweak all timing values (fade speed, speech timeout, NPC reaction delays, etc.) without editing code.

1. In the **Project** panel, right-click on `Assets/Scripts/Core/` (or any folder you prefer)
2. Select **Create > VR Diagnostics > Scenario Timing Config**
3. A new file appears — rename it to `DefaultTimingConfig`
4. Click on it to see all the timing values in the Inspector:
   - **Onboarding Display Duration:** `5` seconds
   - **Task Instruction Display Time:** `8` seconds
   - **Talking Points Display Duration:** `10` seconds
   - **Min Speech Duration:** `3` seconds
   - **Speech Detection Timeout:** `30` seconds
   - **Fade Transition Duration:** `1.5` seconds
   - **Hold Black Duration:** `1` seconds
   - **Pause Between Phases:** `2` seconds
   - **Teacher Response Delay:** `2` seconds
   - **Unsuccessful Pause Duration:** `4` seconds (awkward silence)
   - **NPC Min Stagger Delay:** `0.2` seconds
   - **NPC Max Stagger Delay:** `1.0` seconds
   - **Group Discussion Duration:** `5` seconds
   - **Max Session Duration:** `900` seconds (15 minutes)
   - **Session Warning Time:** `840` seconds (14 minutes)

**Note:** This config asset is a reference for your team. The current scripts already have these values as serialized fields on each component. You can either:
- **(Quick path)** Leave each component's values as-is and adjust them individually in the Inspector
- **(Clean path)** Later wire each component to read from this config — but this is optional and not needed for the deadline

---

## Step 3: Set Up VR Simulation (Required Before Testing)

Unity needs a VR headset (real or simulated) to run the scene. The Meta XR Simulator does **not work on macOS**. Instead, use **Mock HMD + XR Device Simulator** — both are already installed in your project.

**Follow the full setup guide in: `MANUAL_STEPS_VR_SIMULATION.md`**

### Quick summary (do this once):
1. Go to **Edit > Project Settings > XR Plug-in Management** > **PC/Mac/Linux tab**
2. **Check** `Unity Mock HMD`
3. **Uncheck** `OpenXR`
4. In the **Project** panel, go to: `Assets > Samples > XR Interaction Toolkit > 3.1.1 > XR Device Simulator > XRDeviceSimulator`
5. Drag the **`XR Device Simulator`** prefab into the **Hierarchy**
6. Press **Play** — the scene should now run with keyboard/mouse VR controls

### Controls while in Play mode:
- **Right-click + mouse** — look around (head movement)
- **Press `2`** — switch to right controller
- **Left-click** — press UI buttons (trigger)
- **G key** — grab objects (grip)
- **Press `3`** — switch back to head
- Speak into your **Mac microphone** for speech detection

---

## Step 4: Test Complete Flow

This is the most important step. With the Meta XR Simulator connected (Step 3), run through the entire scenario.

### How to start:
1. Make sure Meta XR Simulator is open and ON
2. Press **Play** in Unity
3. The onboarding UI should appear in the Simulator

### Test checklist — go through each item:

**Onboarding:**
- [ ] Welcome message appears
- [ ] Speech check works (microphone test shows audio spectrum)
- [ ] Start button works and transitions to Task 1

**Task 1 — Introduce Yourself:**
- [ ] Teacher introduces the new student (audio plays or silent pause)
- [ ] Task instruction panel appears with talking points
- [ ] Audio spectrum appears (indicating user should speak)
- [ ] **Test Successful:** Speak for 3+ seconds → teacher says "Nice to meet you..." → students smile/nod
- [ ] **Test Unsuccessful:** Stay silent → awkward pause → teacher says "Alright... thank you" → students look away
- [ ] Console shows: `[ResponseEvaluator] Successful` or `Unsuccessful`

**Task 1 → Task 2 Transition:**
- [ ] Teacher announces group exercise
- [ ] Screen fades to black
- [ ] Scene switches to round table arrangement
- [ ] Screen fades back in

**Task 2 — Work with a Team:**
- [ ] User is at the round table with 4 NPCs
- [ ] NPCs discuss among themselves
- [ ] One NPC asks "What's your opinion?"
- [ ] Audio spectrum appears
- [ ] After speaking, peer responds "That makes sense" (successful path)
- [ ] Writing interaction works (pen + paper, if set up in Phase 9)

**Task 2 → Task 3 Transition:**
- [ ] Screen fades to black
- [ ] Scene switches back to classroom
- [ ] Screen fades back in

**Task 3 — Give a Presentation:**
- [ ] Teacher announces presentation time
- [ ] All NPCs look at user
- [ ] Task instruction panel appears
- [ ] Audio spectrum appears
- [ ] **Test Successful:** Speak → student nods → "That makes sense" → teacher says "Thank you, that was clear"
- [ ] **Test Unsuccessful:** Silent → pause → teacher says "Take your time"

**Session End:**
- [ ] Screen fades to black
- [ ] "Session Complete" UI appears
- [ ] Session summary shows duration and tasks completed
- [ ] Console shows: `[DataExporter] Session exported to: ...`

**Pause Menu:**
- [ ] Press **Escape** (in editor) to open pause menu
- [ ] "Resume" button works
- [ ] "End Session" button ends the session early and exports data

**Data Export:**
- [ ] After session ends, check the exported JSON file
- [ ] On Mac, the file is at: `~/Library/Application Support/DefaultCompany/My project/sessions/`
- [ ] Open the JSON file and verify it contains: scenario events, gaze data, speech data, task results

---

## Step 5: Adjust Timing After Playtesting

After testing, you may want to adjust timing. Here are the most common adjustments and where to find them:

| What to adjust | Where to find it | Default |
|---------------|-----------------|---------|
| Speech timeout (how long to wait) | `GameManager` > `Response Evaluator` > **Response Timeout** | 30s |
| Min speech to count as success | `GameManager` > `Response Evaluator` > **Min Speech Duration** | 3s |
| Fade speed | `FadeCanvas` > `Screen Fader` > **Default Fade Duration** | 1s |
| Teacher pause before responding | Teacher NPC > `Teacher Controller` > **Pause Before Response** | 2s |
| Awkward silence duration | Teacher NPC > `Teacher Controller` > **Unsuccessful Pause Duration** | 4s |
| Group discussion length | `NPCGroupManager` > `Student NPC Group` > (in code: groupDiscussionDuration) | 5s |
| Task instruction display time | `ScenarioFlowManager` > Task Controllers > **Talking Points Delay** | 0.5s |
| Session max duration | `GameManager` > `Session Manager` > **Max Session Duration** | 900s |

**Tip:** You can change these values while in Play mode to test different timings. The changes won't save when you stop — but you can note the good values and set them permanently.

---

## Step 6 (Later — Only When Ready to Build for Quest Pro)

These steps are for when you need to build the APK to run on the actual Quest Pro headset. **Skip this for now** and come back when your team is ready for the final build.

### Switch to Android:
1. Go to **File > Build Settings**
2. Select **Android** and click **Switch Platform**

### Quality Settings:
3. Go to **Edit > Project Settings > Quality**
4. Find the quality level marked for **Android** and set:
   - **Pixel Light Count:** `1`
   - **Anti Aliasing:** `4x Multi Sampling`
   - **Shadows:** `Disable Shadows` (saves performance — scene already has baked lightmaps)
   - **VSync Count:** `Don't Sync`

### Player Settings:
5. Go to **Edit > Project Settings > Player** (Android tab):
   - **Color Space:** `Linear`
   - **Auto Graphics API:** Uncheck, keep `Vulkan`
   - **Minimum API Level:** `Android 10.0 (API level 29)`
   - **Scripting Backend:** `IL2CPP`
   - **Target Architectures:** `ARM64` only

### XR Plugin:
6. Go to **Edit > Project Settings > XR Plug-in Management** > **Android tab**:
   - Check **OpenXR**
   - Under OpenXR: verify **Meta Quest** features are enabled

### Build:
7. Connect Quest Pro via USB-C, accept "Allow USB Debugging" on the headset
8. In **File > Build Settings**, select your Quest Pro under **Run Device**
9. Click **Build and Run**

### After building — to go back to Simulator testing:
10. Switch platform back to **PC, Mac & Linux Standalone** in Build Settings

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | Platform set to PC Standalone (for Simulator testing) | [ ] |
| 2 | ScenarioTimingConfig asset created (optional reference) | [ ] |
| 3 | Mock HMD + XR Device Simulator set up (see VR_SIMULATION.md) | [ ] |
| 4 | Full scenario tested with Simulator | [ ] |
| 5 | Timing values adjusted after playtesting | [ ] |
| 6 | Android build for Quest Pro (later, when team is ready) | [ ] |
