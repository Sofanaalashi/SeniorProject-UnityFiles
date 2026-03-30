# Phase 7 — Manual Steps (Unity Editor)

## Overview

Phase 7 adds biometric data capture: eye gaze tracking, heart rate, speech activity logging, and a shared clock to keep all data synchronized. Most of the work is done in code (scripts already created). The manual steps below wire everything into the scene.

---

## Step 1: Add Biometric Components to GameManager

1. Open the scene **"VR Senior Project Scenario"** (located in `Assets/`)
2. Select `GameManager` in the Hierarchy
3. Add these components (Add Component > search by name):
   - `Biometric Synchronizer`
   - `Heart Rate Capture`
   - `Speech Activity Logger`
4. **Note:** `EyeTrackingManager` should already be on a separate object (`EyeTrackingManager`). If not, find or create it.

---

## Step 2: Configure Heart Rate Capture

1. Select `GameManager` in the Hierarchy
2. Find the **Heart Rate Capture** component in the Inspector
3. Set these values:
   - **Sample Interval:** `1` (samples once per second)
   - **Enable Simulation:** checked (this generates fake HR data for testing — the Quest Pro sensor will be used automatically when available)
   - **Simulated Base HR:** `75`
   - **Simulated Variation:** `10`

**Why simulation?** The Quest Pro heart rate sensor is only available on the actual device. Simulation lets you test the full data pipeline in the Editor without the headset.

---

## Step 3: Add NPCTag to All NPCs (For Gaze Target Identification)

The `EyeTrackingManager` uses `NPCTag` to identify what the user is looking at. You need to add this component to every NPC so gaze data records their names.

### Teacher NPC:
1. Select the Teacher NPC (`Adult_Female_Body_01`) in the Hierarchy
2. Click **Add Component** > search `NPCTag` > add it
3. Set **Display Name** to `Teacher`

### Student NPCs (Classroom — 15 NPCs):
For each student NPC in `Front Row NPCs`, `Second Row NPCs`, and `Third Row NPCs`:

1. Select the NPC in the Hierarchy
2. Click **Add Component** > search `NPCTag` > add it
3. Set **Display Name** to something descriptive (e.g., `FrontRow_1`, `FrontRow_2`, `SecondRow_1`, etc.)

**Tip:** You can multi-select all 15 student NPCs (hold Ctrl/Cmd and click each one), then click **Add Component** > `NPCTag` to add it to all at once. Then go back and set individual display names.

### Round Table NPCs (4 NPCs):
If you created the round table NPCs in Phase 6:

1. Select each `GroupStudent_1` through `GroupStudent_4`
2. Add `NPCTag` to each
3. Set display names: `GroupStudent_1`, `GroupStudent_2`, etc.

---

## Step 4: Add NPCTag to Key Scene Objects (Optional but Recommended)

Adding `NPCTag` to important non-NPC objects lets you track what else the user looks at (e.g., are they looking at the floor to avoid eye contact?).

1. Select `TeamWork Tables` in the Hierarchy
   - Add `NPCTag`, set **Display Name** to `TeamWorkTables`

This helps the research team analyze gaze patterns. Objects without `NPCTag` will show as `"None"` in gaze data, which already indicates the user was looking away from people.

---

## Step 5: Verify EyeTrackingManager Setup

1. Find `EyeTrackingManager` in the Hierarchy
2. Check its Inspector settings:
   - **Gaze Ray Max Distance:** `50`
   - **Gaze Layer Mask:** `Everything` (or at minimum, include the layer your NPCs are on)
   - **Fixation Threshold:** `0.05`
   - **Sample Rate:** `0.033` (about 30 samples per second)
   - **Show Debug Ray:** checked (for testing — uncheck before final build)
3. Make sure all NPC GameObjects have **Colliders** (Box Collider or Capsule Collider). The gaze raycast needs something to hit.

### If NPCs don't have Colliders:
For each NPC that is missing a collider:
1. Select the NPC root object
2. **Add Component** > `Capsule Collider`
3. Adjust the collider to roughly cover the character's body:
   - **Center:** `Y: 0.8` (roughly chest height for a seated character)
   - **Radius:** `0.3`
   - **Height:** `1.2`

---

## Step 6: Test Biometric Data Collection

1. Press **Play** in the Unity Editor
2. Complete the onboarding and start the scenario
3. Open the **Console** window (Window > General > Console) and look for these messages:
   - `[BiometricSynchronizer] Recording started at ...` — confirms the shared clock is running
   - `[HeartRateCapture] Started. Sensor available: False, Simulation: True` — confirms HR simulation is active
   - `[SpeechActivityLogger] Started logging.` — confirms speech logging is active
   - `[EyeTrackingManager] Meta eye tracking not found. Falling back to head-gaze` — normal in Editor (uses mouse/head direction instead)
4. Let the scenario run (or end early via Pause Menu > End Session)
5. Check the Console for export messages:
   - `[DataExporter] Session exported to: ...` — the JSON file path
   - The summary should show counts for events, gaze points, HR points, and speech records

### Verify the exported JSON:
1. After the session ends, the Console will show the file path
2. Navigate to that folder on your computer:
   - **macOS:** `~/Library/Application Support/DefaultCompany/[YourProjectName]/sessions/`
   - **Windows:** `%APPDATA%/../LocalLow/DefaultCompany/[YourProjectName]/sessions/`
3. Open the JSON file in any text editor
4. Confirm it contains:
   - `scenarioEvents` — list of events with timestamps
   - `gazeData` — list of gaze points with targets
   - `heartRateData` — list of HR samples (simulated)
   - `speechData` — list of speech start/stop records
   - `taskResults` — results for each task

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | BiometricSynchronizer + HeartRateCapture + SpeechActivityLogger added to GameManager | [ ] |
| 2 | HeartRateCapture configured (simulation enabled for testing) | [ ] |
| 3 | NPCTag added to Teacher NPC with display name | [ ] |
| 4 | NPCTag added to all 15 classroom student NPCs with display names | [ ] |
| 5 | NPCTag added to 4 round table student NPCs (if created) | [ ] |
| 6 | NPCTag added to key scene objects — whiteboard, desk (optional) | [ ] |
| 7 | EyeTrackingManager settings verified | [ ] |
| 8 | All NPCs have Colliders for gaze raycasting | [ ] |
| 9 | Full flow tested — biometric data appears in exported JSON | [ ] |
