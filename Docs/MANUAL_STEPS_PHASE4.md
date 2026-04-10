# Phase 4 — Manual Steps (Unity Editor)

## Step 1: Create the Onboarding UI Canvas

1. In the Hierarchy, right-click > **UI > Canvas**
2. Rename it to `OnboardingCanvas`
3. In the Inspector, set **Canvas** component:
   - **Render Mode:** `World Space`
   - **Width:** `800`, **Height:** `600`
4. Set the **RectTransform**:
   - **Position:** Place it about 1.5m in front of where the user sits (e.g., X: -0.2, Y: 1.5, Z: -5.5)
   - **Scale:** `0.002, 0.002, 0.002` (makes it readable in VR)
5. Add Component > **Canvas Group** (for fade effects)
6. Add Component > **Tracked Device Graphic Raycaster** (replaces regular GraphicRaycaster for VR controller ray interaction)
   - Remove the default **Graphic Raycaster** if present

### Add Background Panel:

7. Right-click `OnboardingCanvas` > **UI > Panel**, name it `BackgroundPanel`
8. **Drag it to be the FIRST child** (above all other elements) so it renders behind everything
9. In Inspector:
   - **Image Color:** `RGBA(20, 30, 50, 220)` (dark navy, semi-transparent)
   - **Anchor:** Stretch-Stretch (hold Alt, click bottom-right stretch option in anchor presets)
10. Add a **Vertical Layout Group** to `BackgroundPanel`:
    - **Padding:** Left `40`, Right `40`, Top `50`, Bottom `40`
    - **Spacing:** `20`
    - **Child Alignment:** Upper Center
    - **Child Control Width:** checked
    - **Child Force Expand Height:** unchecked

### Add UI Elements (all as children of BackgroundPanel):

11. Right-click `BackgroundPanel` > **UI > Text**, name it `WelcomeText`
    - **Font Size:** `28`
    - **Font Style:** Bold
    - **Color:** White
    - **Alignment:** Center
    - **Text:** `Welcome to the VR Experience`
    - Add Component > **Layout Element**, set **Preferred Height:** `200`

12. Right-click `BackgroundPanel` > **UI > Image**, name it `Divider`
    - **Color:** `RGBA(100, 180, 255, 100)` (subtle blue line)
    - Add Component > **Layout Element**, set **Preferred Height:** `2`

13. Right-click `BackgroundPanel` > **UI > Text**, name it `StatusText`
    - **Font Size:** `20`
    - **Color:** `RGBA(200, 200, 200, 255)` (light gray)
    - **Alignment:** Center
    - Add Component > **Layout Element**, set **Preferred Height:** `80`

14. Right-click `BackgroundPanel` > **Create Empty**, name it `StatusRow`
    - Add **Horizontal Layout Group**:
      - **Spacing:** `30`
      - **Child Alignment:** Middle Center
    - Add **Layout Element**, set **Preferred Height:** `50`
    - Inside `StatusRow`, create these children in order:
      - **UI > Image**, name `TrackingIndicator` — **Size:** `25 x 25`, **Color:** Gray
      - **UI > Text**, name `TrackingLabel` — **Text:** `VR Tracking`, **Font Size:** `16`, **Color:** White
      - **UI > Image**, name `SpeechCheckIndicator` — **Size:** `25 x 25`, **Color:** Gray
      - **UI > Text**, name `SpeechLabel` — **Text:** `Microphone`, **Font Size:** `16`, **Color:** White

15. Right-click `BackgroundPanel` > **UI > Button**, name it `StartButton`
    - Set the **Image** component color: `RGBA(40, 120, 200, 255)` (blue)
    - Add Component > **Layout Element**, set **Preferred Height:** `60`
    - Select the child **Text**:
      - **Text:** `Start Experience`
      - **Font Size:** `22`
      - **Color:** White
      - **Font Style:** Bold

16. Right-click `BackgroundPanel` > **UI > Text**, name it `ComfortText`
    - **Text:** `You can pause or exit at any time.`
    - **Font Size:** `14`
    - **Color:** `RGBA(150, 150, 150, 200)` (dim gray)
    - **Alignment:** Center
    - **Font Style:** Italic

### Final OnboardingCanvas hierarchy should be:
```
OnboardingCanvas
  BackgroundPanel (Panel + Vertical Layout Group)
    WelcomeText
    Divider
    StatusText
    StatusRow (Horizontal Layout Group)
      TrackingIndicator (Image)
      TrackingLabel (Text)
      SpeechCheckIndicator (Image)
      SpeechLabel (Text)
    StartButton
      Text
    ComfortText
```

### Wire Up the OnboardingManager:

17. Create an empty GameObject named `OnboardingManager`
18. Add Component > `Onboarding Manager`
19. Drag references into the Inspector:
    - **Onboarding Canvas** ← `OnboardingCanvas`
    - **Welcome Text** ← `WelcomeText`
    - **Status Text** ← `StatusText`
    - **Speech Check Indicator** ← `SpeechCheckIndicator`
    - **Tracking Indicator** ← `TrackingIndicator`
    - **Start Button** ← `StartButton`

---

## Step 2: Create the Task Instruction UI Canvas

1. In the Hierarchy, right-click > **UI > Canvas**
2. Rename it to `TaskInstructionCanvas`
3. Set **Canvas** > **Render Mode:** `World Space`
4. Set **RectTransform:**
   - **Width:** `600`, **Height:** `400`
   - **Position:** Slightly above and in front of the user (e.g., X: -0.2, Y: 2.0, Z: -5.0)
   - **Scale:** `0.002, 0.002, 0.002`
5. Add Component > **Canvas Group**

### Add Task Instruction Elements:

6. Right-click `TaskInstructionCanvas` > **UI > Text**, name it `TaskTitle`
   - **Font Size:** `28`, **Bold**
   - **Anchor:** Top-center

7. Right-click `TaskInstructionCanvas` > **UI > Text**, name it `TaskDescription`
   - **Font Size:** `20`
   - **Anchor:** Middle-center

8. Right-click `TaskInstructionCanvas` > **UI > Text**, name it `TalkingPoints`
   - **Font Size:** `16`
   - **Anchor:** Middle-left
   - This text auto-hides after ~10 seconds

### Wire Up:

9. Add Component > `Task Instruction Panel` to `TaskInstructionCanvas`
10. Drag references:
    - **Title Text** ← `TaskTitle`
    - **Description Text** ← `TaskDescription`
    - **Talking Points Text** ← `TalkingPoints`
    - **Canvas Group** ← the CanvasGroup on this Canvas

---

## Step 3: Create the Audio Spectrum UI Canvas

1. In the Hierarchy, right-click > **UI > Canvas**
2. Rename it to `AudioSpectrumCanvas`
3. Set **Canvas** > **Render Mode:** `World Space`
4. Set **RectTransform:**
   - **Width:** `300`, **Height:** `80`
   - **Position:** Lower-right of user's view (peripheral vision), e.g., X: 0.3, Y: 1.2, Z: -5.5
   - **Scale:** `0.002, 0.002, 0.002`

### Create Spectrum Bars:

5. Right-click `AudioSpectrumCanvas` > **UI > Panel**, name it `BarContainer`
   - Set background to transparent or semi-transparent dark
6. Inside `BarContainer`, create **8 Image objects** (right-click > UI > Image):
   - Name them `Bar0` through `Bar7`
   - Each bar: **Width:** `20`, **Height:** `5` (min height — script animates this)
   - **Color:** Cyan/blue
   - **Anchor:** Bottom, space them horizontally with ~25px gaps
   - Use a **Horizontal Layout Group** on `BarContainer` for auto-spacing:
     - **Spacing:** `5`
     - **Child Alignment:** Bottom
     - **Child Force Expand Width:** checked
     - **Child Control Height:** unchecked (script controls height)

### Wire Up:

7. Add Component > `Audio Spectrum UI` to `AudioSpectrumCanvas`
8. In **Spectrum Bars** array, drag `Bar0` through `Bar7` in order
9. Set **Bar Count:** `8`
10. The canvas starts hidden — scripts activate it during Tasks 1 and 3

---

## Step 4: Create the Pause Menu UI Canvas

1. In the Hierarchy, right-click > **UI > Canvas**
2. Rename it to `PauseMenuCanvas`
3. Set **Canvas** > **Render Mode:** `World Space`
4. Set **RectTransform:**
   - **Width:** `500`, **Height:** `400`
   - **Position:** Directly in front of user at eye level
   - **Scale:** `0.002, 0.002, 0.002`
5. Add Component > **Canvas Group**
6. Add Component > **Tracked Device Graphic Raycaster**
   - Remove default **Graphic Raycaster**

### Add Pause Menu Elements:

7. Add a **Panel** background (semi-transparent dark)

8. Right-click > **UI > Text**, name it `PauseTitle`
   - **Text:** `Paused`
   - **Font Size:** `32`, **Bold**, **Center**

9. Right-click > **UI > Text**, name it `PauseStatusText`
   - **Font Size:** `16`, **Center**

10. Right-click > **UI > Button**, name it `ResumeButton`
    - Button text: `Resume`
    - **Size:** `200 x 50`

11. Right-click > **UI > Button**, name it `EndSessionButton`
    - Button text: `End Session`
    - **Size:** `200 x 50`
    - **Color:** Reddish tint to indicate caution

### Wire Up:

12. Create an empty GameObject named `PauseMenuManager`
13. Add Component > `Pause Menu`
14. Drag references:
    - **Pause Menu Canvas** ← `PauseMenuCanvas`
    - **Resume Button** ← `ResumeButton`
    - **End Session Button** ← `EndSessionButton`
    - **Status Text** ← `PauseStatusText`
    - **Menu Button Action** ← leave empty for now (uses Escape key as fallback)

---

## Step 5: Set Up VRUIManager

1. Select the `GameManager` object in the Hierarchy
2. Add Component > `VR UI Manager`
3. Drag panel references:
   - **Onboarding Panel** ← `OnboardingCanvas`
   - **Task Instruction Panel** ← `TaskInstructionCanvas`
   - **Audio Spectrum Panel** ← `AudioSpectrumCanvas`
   - **Pause Menu Panel** ← `PauseMenuCanvas`

---

## Step 6: Ensure EventSystem Exists

1. Check if there's already an **EventSystem** in the Hierarchy
2. If not, right-click > **UI > Event System**
3. On the EventSystem object:
   - Remove the **Standalone Input Module** (this is for keyboard/mouse, not VR)
   - Add Component > **XR UI Input Module** (from XR Interaction Toolkit)
   - This allows VR controller rays to interact with UI buttons

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | OnboardingCanvas created with welcome text, status, indicators, start button | [ ] |
| 2 | OnboardingManager created and wired to UI elements | [ ] |
| 3 | TaskInstructionCanvas created with title, description, talking points | [ ] |
| 4 | TaskInstructionPanel component added and wired | [ ] |
| 5 | AudioSpectrumCanvas created with 8 bar images | [ ] |
| 6 | AudioSpectrumUI component added and bars assigned | [ ] |
| 7 | PauseMenuCanvas created with resume/end buttons and status text | [ ] |
| 8 | PauseMenu component added and wired | [ ] |
| 9 | VRUIManager on GameManager with all panels assigned | [ ] |
| 10 | EventSystem has XR UI Input Module (not Standalone Input Module) | [ ] |
