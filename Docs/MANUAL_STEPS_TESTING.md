# How to Test the VR Scenario — Step by Step

## Before You Start

Make sure you have completed these steps first:
- Platform is set to **PC, Mac & Linux Standalone** (not Android)
- **Mock HMD** is checked in XR Plug-in Management (PC/Mac tab)
- **OpenXR** is unchecked on the same tab
- **XR Device Simulator** prefab is in the Hierarchy
- If you haven't done these, follow `MANUAL_STEPS_VR_SIMULATION.md` first

---

## Starting the Test

### 1. Press Play
- Click the **Play button** (triangle at the top center of Unity)
- The Game view will show your classroom scene
- You will see the **XR Device Simulator** control panel in the bottom-left corner
- Ignore the control panel for now — you don't need to click on it

### 2. Change to single-eye view (optional — makes it easier to see)
- At the top of the Game view, find the dropdown that says **"Both Eyes"**
- Click it and change to **"Left Eye"**
- Now you see one large view instead of two small ones

---

## Controls You Need to Know

There are only 3 things you need to do during the test:

| What | How | When |
|------|-----|------|
| **Look around** | Press `U`, then right-click + drag mouse | Anytime you want to see around the classroom |
| **Press a button** | Press `T`, aim mouse at button, left-click | When you see a UI button (like "Start") |
| **Speak** | Talk into your Mac microphone | When you see the audio spectrum bar appear |

---

## The Test — Follow These Steps In Order

### Step 1: Look Around the Classroom

1. Click on the **Game view** first (click anywhere on the scene) to give it focus
2. Press **U** on your keyboard — this switches to head control
3. **Hold right-click and drag your mouse** — you will look around the classroom
4. You should see:
   - A classroom with desks and chairs
   - NPCs (student characters) sitting in rows
   - A teacher NPC at the front
   - A floating UI panel (the onboarding screen) somewhere in front of you
5. If you can't find the onboarding panel, try looking slightly down or turning around

---

### Step 2: Complete the Onboarding

1. You should see a panel with a welcome message
2. Press **T** on your keyboard — this switches to controller mode
3. **Move your mouse** to aim at the **Start** button on the panel
4. **Left-click** to press the Start button
5. If the button doesn't respond:
   - Make sure you're in controller mode (press T again)
   - Try aiming more carefully — a laser/ray should appear from the controller
   - Click when the ray is pointing at the button

---

### Step 3: Task 1 — Introduce Yourself

**What happens automatically:**
- The teacher will speak (or pause silently if no audio clips are assigned)
- The teacher points at you
- A task instruction panel appears: "Introduce yourself"
- An audio spectrum bar appears (colorful bars)

**What you need to do:**
1. When you see the audio spectrum bar, **speak into your Mac microphone**
2. Say anything for at least 3 seconds — for example: "Hi, my name is Sarah, I'm from Riyadh, and I like technology"
3. Wait a moment after you stop speaking

**What happens next (Successful path — you spoke):**
- The teacher says "Nice to meet you, thank you for sharing"
- Some students smile and nod
- Check the Console tab — you should see: `[ResponseEvaluator] Successful`

**What happens next (Unsuccessful path — you stayed silent):**
- After 30 seconds of silence, the teacher says "Alright... thank you"
- Students look away
- Check the Console tab — you should see: `[ResponseEvaluator] Unsuccessful`

**Both paths are fine — they're testing different NPC reactions.**

---

### Step 4: Transition to Task 2

**What happens automatically:**
- The teacher announces the group exercise
- The screen **fades to black**
- The scene switches (you move from classroom rows to a round table)
- The screen **fades back in**

**What you need to do:**
- Nothing — just wait and watch
- When the screen comes back, you should be at a round table with 4 NPCs

---

### Step 5: Task 2 — Work with a Team

**What happens automatically:**
- A task instruction panel appears
- The 4 NPCs at your table start discussing among themselves
- After a few seconds, one NPC turns to you and asks "What's your opinion?"
- The audio spectrum bar appears

**What you need to do:**
1. When the audio spectrum appears, **speak into your Mac microphone** again
2. Say anything for 3+ seconds — for example: "I think social media has both positive and negative effects on communication"
3. Wait a moment

**What happens next:**
- A student responds "That makes sense"
- The scene transitions to Task 3

---

### Step 6: Transition to Task 3

**What happens automatically:**
- The screen **fades to black** again
- You move back to the classroom layout
- The screen **fades back in**

**What you need to do:**
- Nothing — just wait

---

### Step 7: Task 3 — Give a Presentation

**What happens automatically:**
- The teacher announces: "Each group will now present one key point"
- The teacher points at you
- **All NPCs turn to look at you**
- A task instruction panel appears
- The audio spectrum bar appears

**What you need to do:**
1. **Speak into your Mac microphone** for 3+ seconds
2. Say anything — for example: "Our group discussed how social media affects communication and we think digital wellness balance is important"
3. Wait a moment

**What happens next (Successful):**
- A student nods
- Another student says "That makes sense"
- The teacher says "Thank you, that was clear"
- Some students nod

**What happens next (Unsuccessful — if you stayed silent):**
- Awkward pause
- Teacher says "Take your time"
- A student looks at another student

---

### Step 8: Session End

**What happens automatically:**
- The screen fades to black
- A "Session Complete" panel appears
- It shows the session duration and how many tasks you completed

**What you need to do:**
1. Check the **Console** tab at the bottom of Unity
2. Look for this message: `[DataExporter] Session exported to: ...`
3. This means your session data was saved successfully

---

### Step 9: Check the Exported Data

1. **Stop** Play mode (press the Play button again)
2. Open Finder on your Mac
3. Press **Cmd + Shift + G** (Go to Folder)
4. Paste this path: `~/Library/Application Support/DefaultCompany/My project/sessions/`
5. Press Enter
6. You should see a JSON file like: `session_abc12345_20260330_214500.json`
7. Open it with any text editor
8. It should contain:
   - `scenarioEvents` — list of everything that happened (task started, NPC reaction, etc.)
   - `gazeData` — eye tracking data (may be empty in simulator)
   - `speechData` — when you spoke and for how long
   - `taskResults` — success/failure for each of the 3 tasks

---

### Step 10: Test the Pause Menu

1. Press **Play** again to start a new session
2. At any point during the scenario, press **Escape** on your keyboard
3. The pause menu should appear with two buttons:
   - **Resume** — click to continue the scenario
   - **End Session** — click to stop early and save the data
4. Test both buttons:
   - First press Escape, then click Resume — scenario continues
   - Then press Escape again, click End Session — session ends and data is exported

---

### Step 11: Test on the Real Quest Pro Headset (Recommended)

Testing with the real headset is much easier — you just look around naturally and point with the controller. No keyboard combos needed.

### Prepare the build:
1. **Stop** Play mode if it's running
2. Go to **Edit > Project Settings > XR Plug-in Management**
3. Click the **PC, Mac & Linux Standalone tab** (desktop icon)
4. **Uncheck** `Unity Mock HMD` (so it doesn't interfere)
5. Click the **Android tab** (robot icon)
6. Make sure **OpenXR** is checked

### Switch platform:
7. Go to **File > Build Settings**
8. Select **Android** on the left
9. Click **Switch Platform** (takes a few minutes)

### Connect the headset:
10. Connect your **Quest Pro to your Mac** using a USB-C cable
11. Put on the headset — if it asks **"Allow USB Debugging?"**, select **Allow**
12. Take off the headset and go back to Unity
13. In Build Settings, click **Refresh** next to **Run Device**
14. Select your Quest Pro from the dropdown

### Build and run:
15. Click **Build and Run**
16. Choose a folder to save the APK (e.g., create a `Builds` folder in your project)
17. Wait for the build to finish — first build takes **5-10 minutes**, be patient
18. The app will automatically install and launch on your Quest Pro

### Test on the headset:
19. Put on the headset — the classroom scene should appear
20. Look around naturally — you should see the onboarding panel right in front of you
21. Point your controller at the **Start** button and press the **trigger** to start
22. When the audio spectrum appears, **speak** (the headset has a built-in microphone)
23. Go through all 3 tasks (same flow as Steps 3-8 above)
24. After the session ends, take off the headset

### Check the exported data:
25. The JSON data is saved **on the Quest Pro** at the app's persistent data path
26. To retrieve it, use **Android File Transfer** or run this in Terminal:
    ```
    adb pull /sdcard/Android/data/com.DefaultCompany.Myproject/files/sessions/ ~/Desktop/sessions/
    ```
27. The JSON files will be on your Desktop in a `sessions` folder

### If Build fails:
- **"No Android SDK"** — go to Unity Hub > Installs > your Unity version > Add Modules > check Android Build Support
- **"IL2CPP not installed"** — same place, check IL2CPP under Android Build Support
- **Quest Pro doesn't appear in Run Device** — make sure USB debugging is allowed on the headset, try unplugging and replugging the cable

---

## What to Check in the Console

During the test, keep an eye on the Console tab. Here are the important messages to look for:

| Message | What it means |
|---------|--------------|
| `[ScenarioManager] State: Onboarding -> Task1_Intro` | Task 1 started |
| `[ResponseEvaluator] Successful` | You spoke enough — NPC positive reactions |
| `[ResponseEvaluator] Unsuccessful` | You didn't speak — NPC negative reactions |
| `[ScenarioManager] State: Task1_Response -> Task2_Transition` | Moving to Task 2 |
| `[ScenarioManager] State: Task3_Response -> SessionEnd` | Scenario is ending |
| `[DataExporter] Session exported to: ...` | Data saved successfully |

**Red errors** you can ignore:
- `Invalid editor window of type: Meta.XR.Guides...` — harmless, ignore it
- `No head device found` — only appears if Mock HMD isn't set up, should not appear now

---

## Quick Summary

The whole test takes about 5-10 minutes:

1. Press Play
2. Look around (U + right-click drag)
3. Press Start button (T + aim + left-click)
4. **Speak** when audio spectrum appears (3 times — once per task)
5. Watch NPC reactions
6. Session ends automatically
7. Check Console for export message
8. Check the JSON file in Finder
9. Test pause menu (Escape key)

**You are testing that:** the scenario flows from start to finish, NPCs react correctly, speech detection works, transitions fade properly, and data gets exported.
