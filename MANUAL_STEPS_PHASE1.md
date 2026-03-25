# Phase 1 — Manual Steps (Unity Editor)

These steps must be done in the Unity Editor after opening the project.

---

## Step 1: Let Unity Resolve New Packages

1. Open the project in Unity 6 (6000.3.10f1)
2. Unity will detect the updated `manifest.json` and begin downloading:
   - `com.unity.xr.openxr`
   - `com.unity.xr.interaction.toolkit`
   - `com.unity.xr.hands`
   - `com.meta.xr.sdk.all` (from Meta's registry)
3. Wait for the progress bar in the bottom-right to finish
4. If Unity asks to upgrade the XR Interaction Toolkit to use the new Input System, click **Yes**
5. If prompted to restart the editor, do so
6. **Verify:** Open `Window > Package Manager` and confirm all 4 packages appear as "Installed"

> **Troubleshooting:** If `com.meta.xr.sdk.all` fails to resolve, the version may not match your Unity version. In Package Manager, search the Meta XR registry and install the latest compatible version manually.

---

## Step 2: Install XR Plug-in Management (if not auto-installed)

1. Go to `Edit > Project Settings > XR Plug-in Management`
2. If XR Plug-in Management is not installed yet, click **Install XR Plug-in Management**
3. Wait for installation to complete

---

## Step 3: Configure XR Plug-in Management

### For Android (Quest Pro):
1. Go to `Edit > Project Settings > XR Plug-in Management`
2. Click the **Android tab** (robot icon)
3. Check **OpenXR**
4. Under OpenXR, click the settings gear icon next to it
5. In the OpenXR settings:
   - **Render Mode:** Set to `Single Pass Instanced` (better performance on Quest)
   - **Depth Submission Mode:** Set to `Depth 16 Bit`
6. Under **Interaction Profiles**, click `+` and add:
   - `Meta Quest Touch Pro Controller Profile`
7. Under **OpenXR Feature Groups**, enable:
   - `Meta Quest` feature set
   - `Eye Tracking` (Meta Quest Pro)
   - `Hand Tracking` (if using hand interaction)

### For PC/Editor testing:
1. Click the **Desktop tab** (monitor icon)
2. Check **OpenXR**
3. Add `Oculus Touch Controller Profile` under Interaction Profiles

---

## Step 4: Configure Android Build Settings

1. Go to `File > Build Profiles`
2. Click **Android** on the left
3. Click **Switch Platform** (wait for reimport if needed)
4. In Android settings:
   - **Texture Compression:** ASTC
   - **Run Device:** Select your Quest Pro if connected via USB
5. Go to `Edit > Project Settings > Player` (Android tab):
   - **Company Name:** Set your team name
   - **Minimum API Level:** `Android 10.0 (API level 29)`
   - **Target API Level:** `Automatic (highest installed)`
   - **Scripting Backend:** `IL2CPP`
   - **Target Architectures:** Check only `ARM64` (uncheck ARMv7)
   - **Install Location:** `Automatic`

---

## Step 5: Replace Camera with XR Rig in the Scene

1. Open the scene: double-click `Assets/VR Senior Project Scenario.unity`
2. In the Hierarchy:
   - Find the `Camera` object under `VR Senior Project Scenario`
   - Right-click it > **Disable** (uncheck the checkbox in Inspector) — don't delete yet in case you need to reference its position
3. Add XR Rig:
   - In the Hierarchy, right-click on empty space
   - Go to `XR > XR Origin (VR)` — this creates an XR Origin with:
     - `XR Origin` component
     - `Camera Offset` child with `Main Camera`
     - `Left Controller` and `Right Controller` children
4. Position the XR Origin:
   - Select the `XR Origin` GameObject
   - Set its Transform Position to match where the student sits (front row, roughly where the old Camera was)
   - **Tip:** Note the old Camera's position from its Transform before disabling it, and use similar coordinates
   - The Y position should be at floor level (0 or the floor height) since XR Origin tracks from floor up
5. Configure XR Origin component:
   - **Tracking Origin Mode:** `Floor`
   - This means the headset height is added on top of the XR Origin's Y position
6. Configure the Main Camera (under Camera Offset):
   - **Clipping Planes Near:** `0.1`
   - **Clipping Planes Far:** `100` (plenty for classroom)
   - **Clear Flags:** `Skybox` (or match existing camera settings)

---

## Step 6: Add Controller Interactors

1. Select the `Left Controller` under XR Origin:
   - Click `Add Component` > search `XR Controller`
   - Click `Add Component` > search `XR Ray Interactor` (for UI interaction)
   - Click `Add Component` > search `XR Interactor Line Visual` (shows the ray)
2. Repeat for `Right Controller`
3. Optionally add `XR Direct Interactor` on the right controller (for grabbing the pen in Task 2)

---

## Step 7: Set Up Eye Tracking in Scene

1. In the Hierarchy, create an empty GameObject: right-click > `Create Empty`
2. Name it `EyeTrackingManager`
3. Click `Add Component` > search `Eye Tracking Manager` (the script we created)
4. Configure in Inspector:
   - **Gaze Ray Max Distance:** `50`
   - **Gaze Layer Mask:** `Everything` (or create a custom layer for gaze targets)
   - **Sample Rate:** `0.033` (30 Hz) — increase to `0.011` (90 Hz) for higher precision if needed
5. Add `NPCTag` component to each NPC root object:
   - Select each NPC in `Front Row NPCs/1`, `Front Row NPCs/2`, ..., `Third Row NPCs/5`
   - Click `Add Component` > search `NPC Tag`
   - Set the `Display Name` field (e.g., "FrontRow_Student1", "Teacher", etc.)
   - Also add it to the Teacher NPC (`Adult_Female_Body_01`)
   - **Tip:** You can multi-select all NPCs and add the component to all at once

---

## Step 8: Set Up Tracking Validator in Scene

1. In the Hierarchy, create an empty GameObject: right-click > `Create Empty`
2. Name it `TrackingValidator`
3. Click `Add Component` > search `Tracking Validator` (the script we created)
4. Optionally create a simple warning UI panel:
   - Right-click in Hierarchy > `UI > Canvas`
   - Set Canvas to **World Space**, position it in front of user view
   - Add a `Text` child saying "Tracking Lost — Please look around slowly"
   - Set the canvas as the `Tracking Warning UI` field on the TrackingValidator
   - This panel will auto-show/hide when tracking is lost/restored

---

## Step 9: Configure Android Manifest Permissions

1. Go to `Edit > Project Settings > Meta XR` (appears after Meta SDK installs)
2. Or manually: go to `Assets/Plugins/Android/AndroidManifest.xml` (Meta SDK may auto-generate this)
3. Ensure these permissions are present:
   ```xml
   <uses-permission android:name="android.permission.RECORD_AUDIO" />
   <uses-feature android:name="oculus.software.eye_tracking" android:required="true" />
   <uses-permission android:name="com.oculus.permission.EYE_TRACKING" />
   <uses-feature android:name="com.oculus.software.heart_rate" android:required="false" />
   ```
4. If using Meta's OVR Manager approach:
   - Add `OVRManager` component to the XR Origin (or a GameManager object)
   - In OVRManager Inspector, under **Quest Features > General**:
     - Set **Eye Tracking Support** to `Required`
     - Set **Hand Tracking Support** to `Controllers and Hands`

---

## Step 10: Test in Editor (Optional)

1. If you have Oculus Link / Quest Link set up:
   - Connect Quest Pro to PC via USB-C or Air Link
   - Press **Play** in Unity Editor
   - The scene should render in the headset
2. If no headset available:
   - Install `XR Device Simulator` from XR Interaction Toolkit samples
   - Go to Package Manager > XR Interaction Toolkit > Samples > Import "XR Device Simulator"
   - This lets you simulate head/hand movement with keyboard+mouse for testing

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | Packages resolved in Unity | [ ] |
| 2 | XR Plug-in Management installed | [ ] |
| 3 | OpenXR enabled for Android with Meta Quest profile | [ ] |
| 4 | Eye Tracking feature enabled | [ ] |
| 5 | Android build settings configured (ARM64, API 29+) | [ ] |
| 6 | Old Camera disabled, XR Origin added and positioned | [ ] |
| 7 | Controllers have XR Controller + XR Ray Interactor | [ ] |
| 8 | EyeTrackingManager added to scene with NPCTag on all NPCs | [ ] |
| 9 | TrackingValidator added to scene | [ ] |
| 10 | Android manifest has mic + eye tracking permissions | [ ] |
| 11 | Test play works (editor or headset) | [ ] |
