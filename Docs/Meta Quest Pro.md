# Meta Quest Pro — Complete Setup & Testing Guide

This guide covers everything from unboxing your Meta Quest Pro to running the VR Diagnostic Classroom project on it.

**Your setup:**
- Mac (macOS)
- Unity 6000.3.10f1
- Meta Quest Pro (brand new)
- USB-C cable
- First time using VR

---

## Part 1: Unbox & Initial Headset Setup

### 1.1 What's in the box
- Meta Quest Pro headset
- Two Touch Pro controllers (with stylus tips)
- USB-C charging cable
- Power adapter
- Partial light blocker (optional face piece)

### 1.2 Charge the headset
1. Plug the USB-C charging cable into the headset and the power adapter
2. Charge until the LED on the side shows **solid green** (full) — takes about 1-2 hours
3. Also charge both controllers by placing them on the magnetic charging dock (if included) or using the included USB-C cable

**IMPORTANT:** The USB-C cable that comes with the Quest Pro is **charging only** — it does NOT support data transfer. To connect the headset to your Mac for development, you need a **USB-C data cable** (e.g., your MacBook charger cable works).

### 1.3 Download Meta Quest app on your phone
1. On your **iPhone or Android phone**, go to the App Store / Google Play
2. Search for **"Meta Quest"** and download the app
3. Open the app and **create a Meta account** (or sign in if you have one)
4. Keep the app open — you'll need it during headset setup

### 1.4 Get to know the headset (before turning it on)

Take a moment to find these physical parts:

**On the headset:**
- **Power button** — right side of the headset, small button
- **Volume buttons** — right side, below the power button (two small buttons: + and -)
- **USB-C port** — left side of the headset (for charging and connecting to Mac)
- **Lenses** — inside, where your eyes go. You can adjust the lens spacing (IPD) by gently sliding them left/right

**On each controller:**
- **Trigger** — the button your index finger rests on (like pulling a trigger). This is your main "click" button
- **Grip button** — the button on the side your middle finger wraps around. Used for grabbing objects
- **Thumbstick** — the small joystick on top. Used for moving around
- **A/B buttons** (right controller) or **X/Y buttons** (left controller) — two buttons on top
- **Menu button** — left controller only, the small button with three lines (=). Opens the system menu

### 1.5 Turn on the headset
1. Press and hold the **power button** on the right side of the headset for 3 seconds
2. The LED will turn on and you'll see the Meta logo inside the headset
3. Put the headset on your head — adjust the top strap and side knobs for a comfortable, stable fit
4. Adjust the lenses until the image looks sharp (slide them gently left or right)

### 1.6 Complete the in-headset setup
The headset will walk you through:
1. **Language selection**
2. **Wi-Fi connection** — connect to your Wi-Fi network
3. **Pair with phone** — the headset will show a pairing code. Enter it in the Meta Quest phone app
4. **Set up Guardian boundary** — the headset will ask you to draw your play area boundary. Look at the floor and trace a safe area with your controller (at least 2m x 2m recommended)
5. **Controller pairing** — the controllers should auto-pair. If not, hold the Menu + Y buttons on the left controller, or Menu + B on the right controller
6. **Software update** — let the headset update if prompted (this can take 10-20 minutes)

### 1.7 Enable Eye Tracking (important for this project)

Your project records eye gaze data, so you need to set up eye tracking:

1. Inside the headset, go to **Settings** (gear icon in the quick menu)
2. Go to **Movement Tracking**
3. Tap **Eye Tracking** and toggle it **ON**
4. Follow the **eye calibration** process: you'll be asked to look at dots that appear on the screen. This takes about 30 seconds
5. When done, it should say "Eye Tracking: Enabled"

If you skip this step, the project will still work — it will fall back to tracking where your head is pointing instead of your eyes.

### 1.8 Get comfortable (spend 5 minutes)

Before doing anything else, spend 5 minutes just getting used to VR:
- **Look around** by turning your head — the whole world moves with you
- **Point** with the controllers — you'll see a laser beam coming from each controller
- **Press the trigger** (index finger button) to click on things the laser is pointing at
- **Press the Menu button** (left controller, the button with three lines ☰) to open the main menu
- Try clicking on a few things in the home environment just to get comfortable
- If you feel dizzy, **take the headset off and take a break** — this is normal for first-time VR users
- Don't worry about the other buttons for now

---

## Part 2: Enable Developer Mode

Developer Mode is required to install your Unity project on the headset. This involves 3 sub-steps: creating a developer team, verifying your account, then enabling the mode.

### 2.1 Create a Developer Team (one-time, on your Mac or phone browser)

Before you can enable Developer Mode, you need to belong to a "developer team" on Meta's dashboard.

1. On your Mac (or phone browser), go to: **https://developer.meta.com/horizon/create-team**
2. Sign in with the **same Meta account** your headset is paired to
3. Fill in a team name (anything is fine, e.g., "SeniorProject")
4. Submit — you now have a developer team

**If the link doesn't work:** Try going to **https://developer.meta.com** and look for "Create New Team" or "Get Started". Meta changes their website often, so the exact location may vary. You can also try the **Meta Quest Developer Hub** app (installed in your Applications folder) — it sometimes lets you create a team directly.

### 2.2 Verify Your Account (one-time)

Meta requires account verification before you can use Developer Mode. You need **one** of these:

- **Option A (easier):** Add a phone number for SMS two-factor authentication to your Meta account
- **Option B:** Add a payment method (credit card) to your Meta account (you won't be charged — it's just for identity verification)

To verify:
1. Go to: **https://developer.meta.com/horizon/verify** (or look for "Verification" in the developer dashboard)
2. Sign in if prompted
3. Choose Option A or B and follow the steps

### 2.3 Enable Developer Mode on the Headset

Once your team is created and account is verified:

1. On your phone, open the **Meta Horizon app** (this is the same as the Meta Quest app — it was renamed)
2. Tap the **headset icon** in the bottom toolbar
3. Your paired headset should appear at the top. **Tap on it** (it shows the model name and status)
4. Tap **Headset Settings** (below the headset image)
5. Tap **Developer Mode**
6. Toggle **Developer Mode ON**

### 2.4 Enable USB Debugging on the Headset

1. Use your **USB-C cable** to connect the headset to your Mac
2. Put on the headset
3. Open the **Quick Settings menu** (the small menu bar that appears when you look down, or press the Oculus button)
4. Tap the **gear icon** (Settings)
5. Go to the **Developer** tab
6. Toggle **MTP Notification ON**
7. A popup will appear: **"Allow USB debugging?"**
8. Check **"Always allow from this computer"**
9. Tap **Allow**

### 2.5 Restart the headset
1. Hold the **power button** for a few seconds
2. Select **Restart** in the headset menu
3. Wait for it to restart

---

## Part 3: Set Up Your Mac

### 3.1 Install Android Build Support in Unity Hub

The Quest Pro runs Android, so Unity needs Android tools to build for it.

1. Open **Unity Hub**
2. Go to **Installs** (left sidebar)
3. Find your Unity **6000.3.10f1** installation
4. Click the **gear icon** (or three dots) next to it
5. Click **Add modules**
6. Check these three modules (they're nested — expand Android Build Support to see the sub-items):
   - **Android Build Support** (the parent checkbox)
     - **OpenJDK** (needed to compile Android code)
     - **Android SDK & NDK Tools** (needed to communicate with the headset)
7. Click **Install** — this downloads several GB, so it may take 15-30 minutes
8. You can continue with Part 1 and Part 2 while this installs

### 3.2 What is "Terminal" and how to open it

You'll need Terminal (a text command app) for a few steps. If you've never used it:

1. Press **Cmd + Space** on your Mac to open Spotlight
2. Type **Terminal** and press Enter
3. A window with a text prompt appears — this is where you type commands
4. After typing a command, press **Enter** to run it

### 3.3 Verify adb is available

`adb` (Android Debug Bridge) is a tool that lets your Mac talk to the headset. It was installed as part of step 3.1.

Open Terminal and type:
```bash
adb devices
```
Press Enter. 

**If you see** `List of devices attached` — adb is working (no devices shown yet because the headset isn't connected).

**If you see** `command not found: adb` — try this longer path instead:
```bash
~/Unity/Hub/Editor/6000.3.10f1/PlaybackEngines/AndroidPlayer/SDK/platform-tools/adb devices
```

**If that also doesn't work**, install it with this command:
```bash
brew install android-platform-tools
```
(If `brew` is not found either, ask me and I'll help you install it.)

### 3.4 Connect headset to Mac

1. Plug the **USB-C cable** into your Mac and into the headset (the port is on the left side of the headset)
2. Put the headset on — you'll see a popup inside VR: **"Allow USB debugging?"**
3. Check the box **"Always allow from this computer"**
4. Tap **Allow** (point your controller and press the trigger)
5. Take the headset off and go back to Terminal on your Mac
6. Type this command and press Enter:
   ```bash
   adb devices
   ```
7. You should see something like:
   ```
   List of devices attached
   2G0YC1234567    device
   ```
   - If it says `device` next to the number — you're connected!
   - If it says `unauthorized` — put the headset on again and accept the USB debugging prompt
   - If nothing appears — try unplugging and replugging the USB-C cable, then run the command again

---

## Part 4: Configure Unity for Quest Pro

### 4.1 Open the project
1. Open Unity Hub
2. Open the project at: `/Users/aeshah.almahmoud/Projects/SeniorProject-UnityFiles`
3. Wait for it to load and compile (may take a few minutes)

### 4.2 Switch to Android platform

The Quest Pro runs Android, so you need to tell Unity to build for Android instead of your Mac.

1. In Unity, go to **File > Build Settings** (or **File > Build Profiles**)
2. In the platform list on the left, select **Android**
3. Click **Switch Platform** (bottom right)
4. Wait — this takes several minutes. Unity will re-process all assets for Android. You'll see a progress bar. Don't close Unity
5. When done, "Android" will have a small Unity icon next to it, meaning it's now the active platform

### 4.3 Configure XR Plug-in Management

This tells Unity which VR headset you're using.

1. Go to **Edit > Project Settings** (a new window opens)
2. In the left sidebar, scroll down and click **XR Plug-in Management**
3. You'll see tabs at the top with platform icons. Click the **Android tab** (the little green Android robot icon)
4. Check **Oculus** (or **Meta XR** — the name depends on your SDK version)
5. That's it — close this if you want, or continue to the next step

### 4.4 Configure Player Settings

These settings control how the app is built and identified on the headset.

1. Still in **Project Settings** (or go to **Edit > Project Settings** again)
2. In the left sidebar, click **Player**
3. Click the **Android tab** (the green Android robot icon at the top)
4. Scroll down to **Other Settings** and change these:
   - **Package Name**: Change it to `com.DefaultCompany.SeniorProjectUnityFiles` (this is like a unique ID for your app — you can pick any name in this format)
   - **Minimum API Level**: Select **API Level 29** or higher from the dropdown
   - **Target API Level**: Select **Automatic (Highest Installed)**
   - **Scripting Backend**: Make sure it says **IL2CPP** (not Mono). IL2CPP makes the app faster on the headset
   - **Target Architectures**: Check **ARM64** only. Uncheck everything else (x86, ARMv7) — the Quest Pro uses ARM64

Don't worry if you don't understand all these terms — just match the values above and you're good.

### 4.5 Configure Meta/Oculus settings

1. Still in **Project Settings**, look in the left sidebar for **Meta XR** or **Oculus**
2. Make sure **Target Devices** includes **Quest Pro**
3. The project already has a config file at `Assets/Oculus/OculusProjectConfig.asset` — this should already have Quest Pro enabled. If you're unsure, click on it in the Project panel and check the Inspector

### 4.6 Check for compile errors before building

Before building, make sure there are no code errors:

1. In Unity, open the **Console** panel (go to **Window > General > Console** if it's not visible)
2. Look for any **red error messages**. Yellow warnings are OK, but red errors will prevent building
3. If there are red errors, they need to be fixed first. Screenshot them and ask me for help
4. If the Console is clean (no red messages) — you're ready to build!

---

## Part 5: Build and Run on the Headset

### 5.1 Open the scene
1. In Unity's **Project** panel, navigate to: `Assets > Scenes`
2. Double-click **VR Senior Project Scenario** to open it

### 5.2 Build and Run
1. Make sure your headset is **connected via USB-C** and **turned on** (screen doesn't need to be active, just powered on)
2. To double-check the connection, open Terminal and run `adb devices` — you should see your device listed
3. In Unity, go to **File > Build and Run** (or open **Build Settings** and click **Build and Run**)
4. A file dialog will pop up asking where to save the APK file. Navigate to your project folder, name it `VRDiagnostics.apk`, and click **Save**
5. Wait for the build to complete — the **first build takes 10-30 minutes**. You'll see a progress bar. Don't close Unity or unplug the headset during this time
6. When the build finishes, Unity will automatically install the app on the headset and launch it
7. Put on the headset — you should see the app running!

**If the build fails:** Check the **Console** panel in Unity for red error messages. Common issues are covered in the Troubleshooting section below.

### 5.3 If Build and Run doesn't launch automatically
1. Put on the headset
2. Go to **App Library** (the grid icon in the bottom menu bar)
3. In the top-right dropdown, change from **All** to **Unknown Sources**
4. You should see your app there — click to launch it

---

## Part 6: Testing the Scenario on the Headset

### What happens when the app launches:

#### Onboarding Screen
- You'll see a welcome message explaining the experience
- The system will check VR tracking and microphone
- When checks pass, a **Start** button appears
- **Point your right controller** at the Start button and **press the trigger** (index finger button) to start

#### Task 1: Introduce Yourself
- The teacher NPC will speak and point at you
- An instruction panel will appear with talking points
- A microphone waveform (audio spectrum) appears — this means **speak out loud**
- Say your introduction (at least 3 seconds of speech for success)
- The teacher and students will react based on your response

#### Task 2: Group Discussion
- The screen fades to black, then you're at a round table
- Student NPCs will discuss among themselves
- One student asks "What's your opinion?"
- Speak your opinion (at least 3 seconds)
- Students react to your response

#### Task 3: Presentation
- Screen fades back to the classroom
- Teacher asks you to present
- All students look at you
- Speak your presentation (at least 3 seconds)
- Students clap (if successful) or look away (if unsuccessful)

#### Session End
- A "Session Complete" screen appears
- Data is exported as JSON to the headset
- You can remove the headset

### Controls during the experience:
| Action | How |
|--------|-----|
| Look around | Move your head |
| Press buttons (Start, UI) | Point right controller + press **trigger** (index finger) |
| Pause | Press the **Menu button** (left controller, three lines icon) or press the Oculus button |
| Exit | Use the pause menu > End Session |

---

## Part 7: Retrieving the Exported Data

After the session ends, the data is saved as a JSON file **on the headset** (not on your Mac). You need to copy it to your Mac to view it.

### 7.1 Make sure the headset is connected
1. Plug the headset into your Mac via USB-C
2. Open **Terminal** (Cmd + Space, type "Terminal", press Enter)
3. Type `adb devices` and press Enter — make sure your device shows up

### 7.2 Check if session files exist
Type this command in Terminal and press Enter:
```bash
adb shell ls /sdcard/Android/data/com.DefaultCompany.SeniorProjectUnityFiles/files/sessions/
```
You should see file names like `session_a3f8c2d1_20260410_143022.json`.

If you see "No such file or directory" — either the session didn't complete, or your package name is different. Replace `com.DefaultCompany.SeniorProjectUnityFiles` with whatever you set in step 4.4.

### 7.3 Copy the files to your Mac
Type this command in Terminal:
```bash
adb pull /sdcard/Android/data/com.DefaultCompany.SeniorProjectUnityFiles/files/sessions/ ~/Desktop/sessions/
```
This copies all session files to a folder called `sessions` on your Desktop.

### 7.4 Open and read the JSON file
1. Go to your **Desktop** and open the **sessions** folder
2. You'll see one or more `.json` files — one per test run
3. **Right-click** a JSON file > **Open With** > **Visual Studio Code** (or any text editor)
4. The file contains all the data from your session:

| Section | What it contains |
|---------|-----------------|
| `sessionId` | A unique ID for this session |
| `startTime` / `endTime` | When the session started and ended |
| `durationSeconds` | How long the session lasted |
| `scenarioEvents` | Timeline of everything that happened (teacher spoke, you spoke, NPC reacted, etc.) |
| `gazeData` | Where you were looking every ~33ms (eye tracking or head direction) |
| `heartRateData` | Heart rate readings every second |
| `speechData` | When you started/stopped speaking, how long each utterance lasted |
| `taskResults` | Whether you passed or failed each of the 3 tasks |

---

## Troubleshooting

### Build fails with "No Android SDK found"
- Go to **Edit > Preferences > External Tools**
- Make sure **Android SDK** path is set (Unity usually auto-detects it from the module you installed)
- If empty, browse to: `~/Unity/Hub/Editor/6000.3.10f1/PlaybackEngines/AndroidPlayer/SDK`

### Build fails with "Gradle build failed"
- Check the Console for the specific error
- Common fix: Go to **Player Settings > Publishing Settings** and check **Custom Main Gradle Template**, then edit the file to fix dependency conflicts

### "No devices found" when building
- Run `adb devices` in Terminal to confirm connection
- Try unplugging and replugging the USB-C cable
- Put the headset on and accept the USB debugging prompt
- Try a different USB-C port on your Mac

### App launches but screen is black
- Wait a few seconds — the scene may be loading
- Check if the XR Rig is properly set up in the scene
- Look around by moving your head — the classroom may be behind you

### No sound / teacher doesn't speak
- Check that audio clips are assigned in Unity:
  - Select the **TeacherController** object in the Hierarchy
  - In the Inspector, check that the audio clip fields are not empty
- Make sure the headset volume is up (use the volume button on the headset)

### Microphone doesn't detect speech
- The Quest Pro has a built-in microphone — it should work automatically
- Check that the app has microphone permission (a popup should appear on first launch)
- If no popup: go to headset **Settings > Apps > your app > Permissions > Microphone > Allow**

### Eye tracking not working
- Quest Pro requires eye tracking setup: in the headset, go to **Settings > Movement Tracking > Eye Tracking** and enable it
- Follow the eye calibration process (you look at dots on the screen)
- The project falls back to head-gaze if eye tracking isn't available, so it will still work

### Performance is slow / low frame rate
- Quest Pro targets 90 FPS. If your scene is too complex:
  - Reduce quality: **Edit > Project Settings > Quality** — set to Medium or Low for Android
  - Check that **Texture Compression** is set to ASTC in Player Settings

---

## Part 8: Testing Plan — Feature Verification Checklist

Use this checklist to systematically verify that every feature works correctly on the headset. Run through the full scenario at least once while checking each item.

**Tip (optional, for advanced debugging):** While the app is running on the headset, you can see live debug messages on your Mac. Open Terminal, type `adb logcat -s Unity` and press Enter. You'll see a stream of messages showing what the app is doing (state changes, speech detection, NPC reactions, etc.). Press **Ctrl + C** to stop. This is useful if something goes wrong and you want to see what happened.

### 8.1 App Launch & Environment

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 1 | App launches without crash | App opens and shows a scene (not a black screen) | |
| 2 | Classroom is visible | You can see desks, chairs, and the classroom environment | |
| 3 | NPCs are present | Teacher and student NPCs are visible in their seats | |
| 4 | NPCs are in correct positions | Students are in rows, teacher is at the front | |
| 5 | XR Rig position is correct | You are seated at a desk, not floating or underground | |
| 6 | Audio works | You can hear sound from the headset speakers | |

### 8.2 Onboarding

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 7 | Onboarding canvas appears | Welcome text and instructions are visible on screen | |
| 8 | Tracking check runs | Status text says "Checking VR tracking..." then shows OK or issue | |
| 9 | Speech check runs | Status text says "Please say something..." — speak and see if it detects | |
| 10 | Speech check indicator turns green | After speaking, the indicator changes color | |
| 11 | Start button becomes clickable | After checks pass, the Start button is enabled | |
| 12 | Start button works | Point controller at Start, press trigger — scenario begins | |

### 8.3 Task 1: Introduce Yourself

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 13 | Teacher speaks introduction | You hear: "Please welcome our new student..." with audio | |
| 14 | Teacher animation plays | Teacher moves lips/gestures while speaking | |
| 15 | Teacher points at you | Teacher does a pointing animation toward you | |
| 16 | Task instruction panel appears | Panel shows "Task 1: Introduce Yourself" with talking points | |
| 17 | Audio spectrum UI appears | Microphone waveform bars appear, indicating you should speak | |
| 18 | Speech detection works | Speak for 3+ seconds — bars move in response to your voice | |
| 19 | **Successful path** | Speak for 3+ seconds, then: | |
| 19a | Teacher responds positively | You hear: "Nice to meet you, thank you for sharing." | |
| 19b | Students react positively | Some students smile and nod | |
| 20 | **Unsuccessful path** | Stay silent or speak < 3 seconds, then: | |
| 20a | Teacher responds with awkward pause | Longer pause, then: "Alright... thank you." | |
| 20b | Students react negatively | One student whispers, others turn heads away | |
| 21 | Task instruction panel hides | Panel disappears after evaluation | |
| 22 | Audio spectrum hides | Waveform bars disappear after evaluation | |

### 8.4 Task 2: Group Discussion

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 23 | Teacher announces group exercise | You hear the group exercise instructions | |
| 24 | Screen fades to black | Smooth fade-out transition (not instant) | |
| 25 | Scene switches to round table | After fade, you're sitting at a round table with students | |
| 26 | Screen fades back in | Smooth fade-in from black | |
| 27 | XR Rig repositioned correctly | You're seated at the round table, not in the old classroom position | |
| 28 | Group table NPCs are present | Students are seated around the round table | |
| 29 | Background chatter plays | You hear soft background student chatter | |
| 30 | Students discuss in sequence | Students take turns talking (conversation parts 1, 2, 3) | |
| 31 | Student asks your opinion | You hear: "What's your opinion?" | |
| 32 | Task instruction panel appears | Panel shows "Task 2: Group Discussion" | |
| 33 | Audio spectrum appears | Waveform bars appear for your response | |
| 34 | **Successful path** | Speak for 3+ seconds: | |
| 34a | Peer responds positively | You hear: "That makes sense." with nodding | |
| 35 | **Unsuccessful path** | Stay silent: | |
| 35a | Peer responds dismissively | Student gives unsuccessful reply | |

### 8.5 Task 3: Presentation

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 36 | Screen fades to black | Smooth fade-out from round table | |
| 37 | Scene switches back to classroom | After fade, you're back in the classroom | |
| 38 | Screen fades back in | Smooth fade-in | |
| 39 | Teacher announces presentations | You hear: "Each group will now present one key point..." | |
| 40 | Teacher points at you | Pointing animation toward you | |
| 41 | All students look at you | All NPCs turn to face you | |
| 42 | Task instruction panel appears | Panel shows "Task 3: Give a Presentation" | |
| 43 | Audio spectrum appears | Waveform bars for your response | |
| 44 | **Successful path** | Speak for 3+ seconds: | |
| 44a | Teacher responds positively | You hear: "Thank you, that was clear." | |
| 44b | Students clap | Quiet clapping sound, students nod | |
| 45 | **Unsuccessful path** | Stay silent: | |
| 45a | Awkward pause | Long silence from teacher | |
| 45b | Teacher says "Take your time" | Gentle prompt | |
| 45c | Students look away | Students break eye contact | |

### 8.6 Session End

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 46 | Screen fades to black | Smooth fade after Task 3 reactions finish | |
| 47 | Completion screen appears | "Session Complete — Thank you for participating" message | |
| 48 | Session summary shows | Duration and tasks completed (3/3) displayed | |
| 49 | Screen fades back in | Fade in to show the completion screen | |

### 8.7 Biometric Data Collection

After a test run, you need to pull the JSON data file from the headset to check these. Follow Part 7 first to get the file, then open it in any text editor (VS Code, TextEdit, etc.) and search for these sections:

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 50 | Eye tracking records data | Open the JSON file. Search for `"gazeData"`. The list should have many entries (not empty `[]`) | |
| 51 | Gaze targets are logged | Inside `gazeData`, look for `"hitTarget"` fields — they should show NPC names or "None" | |
| 52 | Heart rate data recorded | Search for `"heartRateData"`. It should have entries. If `"confidence": 0.5`, it means simulated data (real sensor shows 1.0) | |
| 53 | Speech data recorded | Search for `"speechData"`. You should see entries with `"eventType": "start"` and `"eventType": "stop"` with durations | |
| 54 | Scenario events recorded | Search for `"scenarioEvents"`. This should be a long list of events like TaskStarted, DialoguePlayed, NPCReaction, etc. | |
| 55 | Task results recorded | Search for `"taskResults"`. You should see 3 entries — one for each task — each with `"successful": true` or `false` | |

### 8.8 Data Export

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 56 | JSON file is created | Follow Part 7 to pull the file. If the `adb pull` command copies a file, it exists | |
| 57 | JSON file is not empty | Open the file — it should be a long text file (not empty or just `{}`) | |
| 58 | Session ID is present | At the top of the file, look for `"sessionId"` — it should be a long unique string like `"a3f8c2d1-..."` | |
| 59 | Timestamps are present | Look for `"startTime"` and `"endTime"` — they should show date/time values | |
| 60 | Duration makes sense | Look for `"durationSeconds"` — the number should roughly match how long your test session lasted | |

### 8.9 UI & Interaction

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 61 | UI panels are readable | Text is clear and not too small or too large in VR | |
| 62 | Controller ray works | You can see a ray/laser from your controller pointing at UI | |
| 63 | Buttons respond to hover | Button highlights when you point at it | |
| 64 | Buttons respond to trigger | Pressing trigger activates the button | |
| 65 | Pause menu works | Press Menu button (left controller) — pause menu appears | |
| 66 | Resume works | Press Resume in pause menu — scenario continues | |
| 67 | End Session works | Press End Session in pause menu — goes to session end | |
| 68 | Time pauses when paused | The scenario timer stops while paused | |

### 8.10 NPC Behavior

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 69 | NPCs have idle animations | Students are not frozen/T-posing — they have subtle idle movement | |
| 70 | NPCs look at user when expected | During Task 3, all students turn to look at you | |
| 71 | NPC reactions are staggered | Students don't all react at the exact same time — there's natural delay | |
| 72 | Teacher lip sync / talk animation | Teacher's mouth moves when speaking | |
| 73 | NPCs reset after reactions | After reactions finish, NPCs return to idle state | |

### 8.11 Edge Cases

| # | Test | How to verify | Pass/Fail |
|---|------|---------------|-----------|
| 74 | Timeout works | Stay completely silent for 30 seconds — system should auto-evaluate as Unsuccessful | |
| 75 | Session max duration | If the session reaches 15 minutes, it auto-ends | |
| 76 | Pause during speech detection | Pause while audio spectrum is active — speech timer should stop | |
| 77 | End session early | Use pause menu to end session early — data should still export | |

---

### How to Run the Tests

**First run (happy path):** Go through the entire scenario normally, speaking during all 3 tasks for 3+ seconds each. Check all the "Successful path" items.

**Second run (failure path):** Go through again but stay silent during all 3 tasks. Check all the "Unsuccessful path" items and the timeout behavior.

**Third run (edge cases):** Test pause menu, end session early, and check data export.

After each run, pull the JSON data:
```bash
adb pull /sdcard/Android/data/com.DefaultCompany.SeniorProjectUnityFiles/files/sessions/ ~/Desktop/sessions/
```

Open the JSON file and verify sections 8.7 and 8.8.

---

## Quick Reference

| Task | Command / Action |
|------|-----------------|
| Check headset connection | `adb devices` |
| Install APK manually | `adb install -r VRDiagnostics.apk` |
| View app logs in real-time | `adb logcat -s Unity` |
| Pull session data | `adb pull /sdcard/Android/data/<package>/files/sessions/ ~/Desktop/` |
| Uninstall the app | `adb uninstall com.DefaultCompany.SeniorProjectUnityFiles` |
| Take screenshot from headset | `adb shell screencap /sdcard/screenshot.png && adb pull /sdcard/screenshot.png ~/Desktop/` |
| Restart headset via Terminal | `adb reboot` |
