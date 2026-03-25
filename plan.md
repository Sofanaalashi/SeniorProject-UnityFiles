# VR Diagnostic Scenario - Unity Implementation Plan

## Project Context
A VR experience on **Meta Quest Pro** simulating a classroom social scenario to help diagnose social anxiety. The user (patient) completes 3 structured tasks while biometric data (eye gaze, heart rate, speech) is captured. NPCs react dynamically based on perceived success/failure of each task.

**Unity Version:** 6000.3.10f1 (Unity 6)
**Target Device:** Meta Quest Pro
**Scene:** "VR Senior Project Scenario" (classroom with 15 NPCs in 3 rows + teacher + TeamWork Tables)

---

## Team Assignment

| Person | Phases | Focus Area |
|--------|--------|------------|
| **Person 1** | Phases 1-5 | VR Foundation, Core Architecture, NPC System, UI System, Audio System |
| **Person 2** | Phases 6-11 | Scenario Flow, Biometric Capture, Scene Transitions, Interactions, Evaluation, Polish & Testing |

---

## Phase 1: VR Foundation & XR Setup — `Person 1`

### 1.1 Install Required XR Packages
> **Can be done by Claude (code/config)** + **Manual (Unity Editor confirmation)**

- [ ] Add to `Packages/manifest.json`:
  - `com.unity.xr.openxr`
  - `com.unity.xr.interaction.toolkit`
  - `com.unity.xr.hands` (hand tracking)
  - `com.meta.xr.sdk.all` or individual Meta XR packages (via Meta's scoped registry)
- [ ] Add Meta's scoped registry to `manifest.json` for Quest Pro packages
- [ ] Wait for Unity to resolve and import packages

### 1.2 Configure XR Project Settings
> **Manual (Unity Editor)**

- [ ] Open `Edit > Project Settings > XR Plug-in Management`
- [ ] Enable **OpenXR** as the XR plug-in for Android platform
- [ ] Add **Meta Quest Touch Pro Controller Profile** under OpenXR feature sets
- [ ] Enable **Eye Tracking** feature (Meta Quest Pro specific)
- [ ] Set **Rendering Mode** to Multi-Pass or Single-Pass Instanced
- [ ] Configure Android build settings (ARM64, minimum API level 29+)

### 1.3 Replace Camera with XR Rig
> **Manual (Unity Editor)** — must be done in scene view

- [ ] Delete or disable the existing `Camera` object in "VR Senior Project Scenario"
- [ ] Add an **XR Origin (XR Rig)** prefab to the scene
- [ ] Position the XR Rig at the student's desk/seat location (front of classroom)
- [ ] Configure the XR Rig with:
  - Main Camera (head-mounted)
  - Left/Right Controller objects
  - Hand tracking visuals (optional, for pen interaction in Task 2)
- [ ] Adjust the XR Origin's tracking origin mode to **Floor**
- [ ] Set camera clipping planes appropriate for classroom scale

### 1.4 Configure Meta Quest Pro Eye Tracking
> **Can be done by Claude (C# script)** + **Manual (Editor setup)**

- [ ] Create `EyeTrackingManager.cs` script to access Quest Pro eye tracking API
  - Initialize OVREyeGaze or OpenXR eye tracking extension
  - Expose combined gaze direction (origin + direction)
  - Calculate gaze fixation targets (which NPC/object user is looking at)
  - Log gaze data with timestamps (target, duration, position)
- [ ] Attach to XR Rig or a dedicated manager GameObject
- [ ] Set up raycasting from gaze direction to detect what user looks at

### 1.5 Set Up 6DoF Tracking Confirmation
> **Can be done by Claude (C# script)**

- [ ] Create `TrackingValidator.cs` to verify 6DoF tracking is active at session start
- [ ] Display warning UI if tracking is lost during session
- [ ] Log tracking quality metrics

---

## Phase 2: Core Scenario Architecture — `Person 1`

### 2.1 Scenario State Machine (Main Controller)
> **Can be done by Claude (C# script)**

- [ ] Create `ScenarioManager.cs` — central state machine controlling the entire flow
  - Define states: `Onboarding`, `Task1_Intro`, `Task1_Response`, `Task2_Transition`, `Task2_GroupWork`, `Task2_Response`, `Task3_Presentation`, `Task3_Response`, `SessionEnd`
  - Implement state transitions with configurable timing
  - Fire Unity Events at each state change (for biometric event markers)
  - Include pause/exit functionality (user safety — can stop at any time)
- [ ] Create `ScenarioState.cs` enum for all states
- [ ] Create `ScenarioEvent.cs` — custom UnityEvent system for event-driven architecture
  - Event types: `TaskStarted`, `TaskCompleted`, `NPCReaction`, `UserSpeechDetected`, `UserGazeEvent`, `SceneTransition`
  - Each event carries a timestamp for biometric synchronization

### 2.2 Session Data Manager
> **Can be done by Claude (C# script)**

- [ ] Create `SessionManager.cs` to handle:
  - Session ID generation (GUID)
  - Session start/end timestamps
  - Session timer (track 7-15 minute duration)
  - References to all data loggers
- [ ] Create `SessionData.cs` data model (serializable class):
  - `sessionId`, `startTime`, `endTime`, `duration`
  - List of `ScenarioEvent` records
  - List of `GazeDataPoint` records
  - List of `HeartRateDataPoint` records
  - List of `SpeechActivityRecord` records
  - Task completion results (success/failure per task)

### 2.3 Event Logger & Data Export
> **Can be done by Claude (C# script)**

- [ ] Create `EventLogger.cs` — records all scenario events with timestamps
  - Subscribes to ScenarioManager events
  - Logs to in-memory list during session
  - Exports to local JSON file on session end
- [ ] Create `DataExporter.cs` — writes session data to local storage
  - Save path: `Application.persistentDataPath/sessions/`
  - JSON format with all biometric + event data
  - Include file naming convention: `session_{id}_{timestamp}.json`
- [ ] Ensure no cloud storage (project constraint: local only)

---

## Phase 3: NPC System — `Person 1`

### 3.1 NPC Controller Base
> **Can be done by Claude (C# script)**

- [ ] Create `NPCController.cs` — base MonoBehaviour for all student NPCs
  - Reference to Animator component
  - Current behavior state (idle, looking at user, whispering, nodding, smiling, turning away)
  - Method to trigger behavior changes from ScenarioManager
  - Gaze target system (where NPC looks — IK-based head/eye look-at)
- [ ] Create `NPCBehavior.cs` enum: `Idle`, `LookAtUser`, `LookAway`, `Whisper`, `Nod`, `Smile`, `TurnHead`, `Discuss`

### 3.2 Teacher NPC Controller
> **Can be done by Claude (C# script)** + **Manual (animation setup)**

- [ ] Create `TeacherController.cs` — extends NPC logic for the teacher character
  - Dialogue queue system (plays pre-defined dialogue sequences)
  - Pointing animation trigger (points at user during Task 1)
  - State-specific behaviors:
    - **Task 1:** Talks to class, introduces user, points at user, says "Alright... thank you" or waits silently
    - **Task 2:** Explains group exercise, tells students to form groups, says "I'll ask someone from each group to present"
    - **Task 3:** Says "Each group will now present one key point", tells user to present, says "Thank you, that was clear" or "Take your time"
  - Walking/gesturing animations during speaking
- [ ] **Manual:** Record or obtain teacher dialogue audio clips (or use TTS):
  - "Please welcome our new student. Would you like to stand up and introduce yourself?"
  - "Alright... thank you."
  - "Nice to meet you, thank you for sharing. Please take your seat."
  - "Discuss the effects of social media on people and summarize your discussion. I'll ask someone from each group to present."
  - "Each group will now present one key point from your discussion."
  - "Thank you, that was clear."
  - "Take your time."

### 3.3 Student NPC Behaviors
> **Can be done by Claude (C# script)** + **Manual (animation assignment)**

- [ ] Create `StudentNPCGroup.cs` — manages groups of student NPCs for coordinated behaviors
  - Front Row NPCs (1-5), Second Row NPCs (1-5), Third Row NPCs (1-5)
  - Methods: `AllLookAtUser()`, `AllLookAway()`, `RandomWhisper()`, `RandomNod()`, `RandomSmile()`
  - Staggered timing (not all react simultaneously — feels more natural)
- [ ] Implement specific NPC reaction sets:

  **Task 1 — Successful Response:**
  - Teacher: "Nice to meet you, thank you for sharing. Please take your seat."
  - Some students smile and nod encouragingly
  - Small pause before teacher responds

  **Task 1 — Unsuccessful Response (Increased Social Tension):**
  - One student whispers quietly
  - Students turn their heads away
  - Longer pause / awkward silence

  **Task 2 — Group Discussion:**
  - 4 students at round table discuss briefly among themselves
  - Students turn to look at user and one asks "What's your opinion?"
  - Peer responds positively: "That makes sense"

  **Task 3 — Successful Response:**
  - One student nods while listening
  - A peer responds positively: "That makes sense"
  - Teacher: "Thank you, that was clear"
  - Some students nod

  **Task 3 — Unsuccessful Response:**
  - Slight pause before someone continues the discussion
  - Brief/minimal response from peers
  - Teacher waits silently before saying "Take your time"
  - One student looks at another briefly

### 3.4 NPC Look-At / IK System
> **Can be done by Claude (C# script)**

- [ ] Create `NPCLookAt.cs` using Animation Rigging or built-in IK
  - Head rotation toward target (user's XR camera position)
  - Eye look-at (if character models support it via blendshapes)
  - Smooth interpolation (not snapping)
  - Weight control (partial look vs. full look)
- [ ] The existing `CharacterMover.cs` already has IK support — evaluate reusing its `IKHandler`
- [ ] Configure look-at constraints for each of the 15+ NPCs

### 3.5 NPC Animation Setup
> **Manual (Unity Editor)** — requires Animator Controller configuration

- [ ] Review available animations in `Assets/ithappy/City_Characters/Animations/`:
  - Adult animations (25): check for sitting, idle, talking, gesturing
  - Other animations (28): check for clapping, nodding-like motions
- [ ] Create or modify **Animator Controllers** for:
  - **Seated Student Controller:** Idle sitting, look around, whisper, nod, smile, turn head
  - **Standing Teacher Controller:** Idle standing, walk, point, gesture while talking
  - **Group Discussion Controller:** Seated at round table, talking, listening, gesturing
  - **Presentation Audience Controller:** Seated, looking at presenter, nodding, looking away
- [ ] Map animation transitions with trigger parameters:
  - `LookAtUser` (bool), `Whisper` (trigger), `Nod` (trigger), `Smile` (trigger), `TurnAway` (trigger), `Stand` (trigger)
- [ ] **If needed:** Source additional animations for missing behaviors:
  - Whispering animation
  - Subtle head nod
  - Shoulder shrug / looking uncomfortable
  - Writing animation
  - Pointing gesture (teacher)

### 3.6 NPC Facial Expressions
> **Can be done by Claude (C# script)** — leverages existing FacePicker system

- [ ] Use the existing `FacePicker.cs` and `FaceType.cs` (17 expressions available: Anger, Happy, Sad, Neutral, Surprised, etc.)
- [ ] Create `NPCExpressionController.cs` to change NPC faces based on scenario state:
  - Neutral during idle
  - Happy/Smile during encouraging responses
  - Neutral/slightly negative during unsuccessful responses
- [ ] Sync expression changes with animation triggers

---

## Phase 4: UI System — `Person 1`

### 4.1 VR World-Space UI Framework
> **Can be done by Claude (C# script)** + **Manual (Canvas placement)**

- [ ] Create World-Space Canvas prefab for VR UI panels
  - Configure Canvas to world space rendering
  - Set appropriate scale for VR readability (e.g., 0.001 scale factor)
  - Add Canvas to follow user or be fixed in space (depending on context)
- [ ] Set up `UnityEngine.UI` or **UI Toolkit** for VR-compatible interaction
- [ ] Create `VRUIManager.cs` to manage showing/hiding UI panels

### 4.2 Onboarding UI
> **Can be done by Claude (C# script)** + **Manual (UI layout in Editor)**

- [ ] Create onboarding panel with:
  - Welcome message / experience description
  - **Speech Check** — microphone test (user speaks, sees audio feedback confirming mic works)
  - **6DoF confirmation** — visual indicator that tracking is working
  - **UI Familiarity guides** — brief tutorial on how to interact (look, point, speak)
  - **Start Button** — VR button (gaze or controller ray interaction) to begin the scenario
  - Consent/comfort reminder: "You can pause or exit at any time"
- [ ] Create `OnboardingManager.cs` to sequence the onboarding steps

### 4.3 Task Instruction UI
> **Can be done by Claude (C# script)**

- [ ] Create `TaskInstructionPanel.cs` — reusable UI panel for task descriptions
  - Title (e.g., "Task 1: Introduce Yourself")
  - Brief description of what to do
  - Talking points / suggestions (bullet points that appear then auto-hide after a few seconds)
  - Fade in/out animations
- [ ] Task-specific instruction content:

  **Task 1 Panel:**
  - "Stand up and introduce yourself to the class"
  - Talking points: Name, where you're from, your interests (appear briefly then disappear)

  **Task 2 Panel:**
  - "Discuss the effects of social media and write a summary"
  - Talking points: Key discussion topics to consider

  **Task 3 Panel:**
  - "Present one key point from your group's discussion"
  - Talking points: Summarize, speak clearly, address the class

### 4.4 Audio Spectrum Visualizer
> **Can be done by Claude (C# script)**

- [ ] Create `AudioSpectrumUI.cs` — visual feedback showing user is being heard
  - Appears while user is speaking (microphone input detected)
  - Simple animated bars or waveform visualization
  - Uses `Microphone` class + `AudioSource.GetSpectrumData()`
  - Positioned in user's peripheral vision (not obstructing view)
- [ ] Show during Task 1 (introduction) and Task 3 (presentation)

### 4.5 Pause / Exit Menu
> **Can be done by Claude (C# script)**

- [ ] Create `PauseMenu.cs` — accessible via controller button (e.g., Menu button)
  - "Resume" button
  - "End Session" button (graceful exit, saves partial data)
  - Comfort level check
- [ ] Pausing freezes NPC animations and scenario timer

---

## Phase 5: Audio System — `Person 1`

### 5.1 Spatial Audio Setup
> **Manual (Unity Editor)** + **Can be done by Claude (C# script)**

- [ ] Configure Unity Audio to use spatialization (built-in or Meta spatial audio)
- [ ] Add AudioSource components to:
  - Teacher NPC (for dialogue)
  - Whispering student NPCs
  - Ambient classroom sounds (subtle background noise)
- [ ] Set 3D spatial blend to 1.0 for all character audio sources
- [ ] Configure audio rolloff curves appropriate for classroom size

### 5.2 Dialogue System
> **Can be done by Claude (C# script)** + **Manual (audio clip import)**

- [ ] Create `DialogueManager.cs`:
  - Play audio clips in sequence with timing
  - Sync with NPC lip movement (basic mouth open/close via blendshapes or animation)
  - Trigger subtitle UI (optional, for accessibility)
  - Callback events on dialogue completion (to advance scenario state)
- [ ] Create `DialogueLine.cs` data class:
  - AudioClip reference
  - Speaker name
  - Subtitle text
  - Duration
- [ ] **Manual:** Import all dialogue audio files (pre-recorded or TTS-generated):
  - Teacher lines (7+ clips)
  - Student lines: "What's your opinion?", "That makes sense", whisper sounds
  - Ambient classroom murmur

### 5.3 Microphone Input & Speech Detection
> **Can be done by Claude (C# script)**

- [ ] Create `SpeechDetector.cs`:
  - Access device microphone via `Microphone.Start()`
  - Detect voice activity (amplitude threshold-based)
  - Track speech duration, start/end timestamps
  - Flag speech events for biometric logging
  - Calculate speech volume level for audio spectrum UI
- [ ] Note: Actual speech-to-text is NOT required; only detection of speaking activity
- [ ] Log speech activity data: `{ timestamp, duration, avgAmplitude }`

---

## Phase 6: Scenario Flow Implementation — `Person 2`

### 6.1 Experience Onboarding Phase
> **Can be done by Claude (C# script)**

- [ ] Implement in `ScenarioManager.cs` → `OnboardingState`:
  1. User enters VR, sees classroom from seated position
  2. Onboarding UI appears with speech check + guides
  3. User completes speech check (speak into mic, see spectrum response)
  4. 6DoF tracking confirmed
  5. User presses "Start" button
  6. Transition to Task 1
- [ ] Start biometric data recording (eye gaze, heart rate, speech) from this point

### 6.2 Task 1: Introduce Yourself to the Class
> **Can be done by Claude (C# script)**

- [ ] Implement `Task1Controller.cs`:
  1. Teacher animation: walks/stands at front, talks to class about new student
  2. Teacher points at user → "Would you like to stand up and introduce yourself?"
  3. Task instruction UI appears with talking points (auto-hides after ~10 seconds)
  4. Audio spectrum appears indicating user should speak
  5. **Biometric capture active:** eye gaze tracking, heart rate logging, speech detection
  6. Wait for user speech activity (or timeout after configurable duration)
  7. Evaluate response: `Successful` or `Unsuccessful` based on:
     - Did user speak? (speech detected = successful path)
     - Speech duration above minimum threshold
  8. Trigger appropriate NPC reactions (see 3.3)
  9. Transition to Task 2

### 6.3 Task 1 → Task 2 Transition
> **Can be done by Claude (C# script)** + **Manual (scene setup)**

- [ ] After Task 1 response:
  1. Teacher talks about the in-class exercise
  2. Teacher says: "Discuss the effects of social media on people and summarize your discussion. I'll ask someone from each group to present"
  3. Teacher tells students to go in groups to work on it
  4. **Fade to black** (screen transition)
  5. **Fade in** to new seating arrangement: user at a round table with 4 other students
- [ ] **Manual:** Set up the round table arrangement in the scene:
  - Use existing `TeamWork Tables` objects in the hierarchy
  - Position 4 student NPCs around the table
  - Position the XR Rig/user at one seat
  - This can be a teleport of the XR Rig or a second seating area in the scene

### 6.4 Task 2: Work with a Team
> **Can be done by Claude (C# script)**

- [ ] Implement `Task2Controller.cs`:
  1. Fade in: user is seated at round table with 4 students
  2. Task 2 UI appears with brief description
  3. Students discuss briefly among themselves (ambient group talk audio + discussion animations)
  4. Students turn to look at user
  5. One student asks: "What's your opinion?"
  6. Audio spectrum appears — user is expected to speak
  7. Wait for user speech or timeout
  8. User is asked to write the summarization/talking points
  9. **Writing interaction:** User picks up pen (controller grab) and writes on paper (lines appear on paper as visual feedback — no actual handwriting recognition needed)
  10. Peer responds: "That makes sense" (successful) or brief/minimal response (unsuccessful)
  11. Transition to Task 3

### 6.5 Task 2 → Task 3 Transition
> **Can be done by Claude (C# script)**

- [ ] After Task 2:
  1. Teacher announces: "Each group will now present one key point from your discussion"
  2. Teacher tells user to present
  3. Optional fade transition or user stands up in place

### 6.6 Task 3: Give a Presentation
> **Can be done by Claude (C# script)**

- [ ] Implement `Task3Controller.cs`:
  1. Task description appears — user is asked to stand and present
  2. Talking points appear briefly
  3. All students look at user (IK look-at activated for all NPCs)
  4. Audio spectrum appears while user speaks
  5. **Biometric capture active:** eye gaze, heart rate, speech activity
  6. Wait for user speech or timeout
  7. Evaluate response → branch to Successful or Unsuccessful:

  **Successful path:**
  - One student nods while listening
  - A peer responds: "That makes sense"
  - Teacher: "Thank you, that was clear"
  - Some students nod

  **Unsuccessful path:**
  - Slight pause / silence
  - Teacher waits silently then says: "Take your time"
  - One student looks at another briefly
  - Increased perceived social tension

  8. Session ends after Task 3 response

### 6.7 Session End
> **Can be done by Claude (C# script)**

- [ ] Implement session wrap-up:
  1. Stop all biometric data recording
  2. Fade to black
  3. Show "Session Complete" UI with comfort check
  4. Export all session data to local JSON
  5. Display session summary (optional): duration, tasks completed
  6. Provide option to remove headset

---

## Phase 7: Biometric Data Capture Integration — `Person 2`

### 7.1 Eye Gaze Tracking System
> **Can be done by Claude (C# script)**

- [ ] Create `GazeTracker.cs`:
  - Sample eye gaze at configurable rate (e.g., 30-90 Hz)
  - Raycast from gaze to determine fixation target (NPC, object, floor, etc.)
  - Track fixation duration per target
  - Detect gaze avoidance patterns (looking away from NPCs/teacher)
  - Log: `{ timestamp, gazeOrigin, gazeDirection, hitTarget, fixationDuration }`
- [ ] Create `GazeDataPoint.cs` serializable data model
- [ ] Tag all NPCs and key objects for gaze target identification

### 7.2 Heart Rate Data Capture
> **Can be done by Claude (C# script)**

- [ ] Create `HeartRateCapture.cs`:
  - Interface with Meta Quest Pro's heart rate sensor (via OVR plugin or OpenXR extension)
  - If direct API unavailable, create interface for external HR monitor data input
  - Sample at regular intervals
  - Log: `{ timestamp, heartRate, confidence }`
- [ ] Create `HeartRateDataPoint.cs` serializable data model
- [ ] Handle connection loss gracefully (continue scenario, log gap in data)

### 7.3 Speech Activity Logger
> **Can be done by Claude (C# script)**

- [ ] Create `SpeechActivityLogger.cs`:
  - Subscribes to `SpeechDetector.cs` events
  - Records speech onset/offset with timestamps
  - Calculates: total speech duration, number of utterances, average volume
  - Log: `{ timestamp, eventType (start/stop), amplitude, duration }`
- [ ] Create `SpeechActivityRecord.cs` serializable data model

### 7.4 Event-Biometric Synchronization
> **Can be done by Claude (C# script)**

- [ ] Create `BiometricSynchronizer.cs`:
  - Maintains a shared clock (Time.realtimeSinceStartup or System.DateTime)
  - All data loggers (gaze, HR, speech, scenario events) use this shared timestamp
  - Aligns VR scenario events with biometric data streams
  - Produces a unified timeline in the exported session data
- [ ] Ensure timestamp precision to milliseconds

---

## Phase 8: Scene Transitions & Visual Effects — `Person 2`

### 8.1 Fade to Black System
> **Can be done by Claude (C# script)**

- [ ] Create `ScreenFader.cs`:
  - Full-screen fade overlay (black quad in front of VR camera, or post-processing)
  - `FadeOut(duration)` → screen goes black
  - `FadeIn(duration)` → screen returns to normal
  - Coroutine-based with configurable duration
  - Use OVRScreenFade if using Meta SDK, or custom shader approach
- [ ] Used for Task 1 → Task 2 transition (classroom to round table)

### 8.2 Scene Arrangement Switching
> **Manual (Unity Editor)** + **Can be done by Claude (C# script)**

- [ ] Set up two arrangements within the same scene:
  - **Arrangement A (Tasks 1 & 3):** Classroom layout — user at desk, teacher at front, 15 NPCs in rows
  - **Arrangement B (Task 2):** Round table layout — user at round table with 4 NPCs
- [ ] Create `SceneArrangementManager.cs`:
  - Toggle between arrangements (enable/disable GameObjects)
  - Move XR Rig to appropriate position
  - Reposition/reassign NPCs as needed
- [ ] **Manual:** Position TeamWork Tables and configure round table seating in Editor

---

## Phase 9: Interaction System — `Person 2`

### 9.1 VR Controller Interaction Setup
> **Manual (Unity Editor)** + **Can be done by Claude (C# script)**

- [ ] Configure XR Interaction Toolkit:
  - Ray Interactor on dominant hand controller (for UI interaction)
  - Direct Interactor (for grabbing pen in Task 2)
- [ ] Create `VRInteractionManager.cs`:
  - Switch interaction modes based on task context
  - Enable/disable interactors as needed

### 9.2 Pen & Writing Interaction (Task 2)
> **Can be done by Claude (C# script)** + **Manual (pen model + paper setup)**

- [ ] Create `PenInteractable.cs`:
  - XR Grab Interactable on pen object
  - When grabbed and touching paper surface, show writing lines
- [ ] Create `PaperWritingFeedback.cs`:
  - Detect pen contact with paper collider
  - Spawn line renderers or reveal pre-drawn text/lines as visual feedback
  - No actual handwriting recognition — just simulate writing appearing
- [ ] **Manual:**
  - Import or create a simple pen 3D model
  - Create a paper/notepad object at the round table
  - Add colliders for pen-paper interaction detection

### 9.3 Standing Up Mechanic
> **Can be done by Claude (C# script)**

- [ ] For Tasks 1 & 3 where user is asked to "stand up":
  - Detect user head height change (VR tracking) as standing indicator
  - OR provide a "Stand Up" UI button that triggers a virtual stand (camera height shift)
  - Log stand-up event for biometric data

---

## Phase 10: Success/Failure Evaluation System — `Person 2`

### 10.1 Response Evaluator
> **Can be done by Claude (C# script)**

- [ ] Create `ResponseEvaluator.cs`:
  - Determines if user response is "Successful" or "Unsuccessful" for each task
  - Criteria:
    - **Speech detected:** Did the user speak? (primary indicator)
    - **Speech duration:** Above minimum threshold (e.g., 3+ seconds)
    - **Speech timing:** Response within reasonable time window
  - Returns `ResponseResult` enum: `Successful`, `Unsuccessful`
  - Note: This is for NPC reaction branching only, NOT clinical diagnosis

### 10.2 NPC Reaction Orchestrator
> **Can be done by Claude (C# script)**

- [ ] Create `NPCReactionOrchestrator.cs`:
  - Receives `ResponseResult` from evaluator
  - Triggers coordinated NPC behaviors based on result:
    - **Successful:** Encouraging responses (nods, smiles, positive dialogue)
    - **Unsuccessful:** Social tension cues (silence, looking away, whispering, averted gaze)
  - Configurable timing and randomization for natural feel
  - Different reaction sets per task (see Phase 3.3 details)

---

## Phase 11: Polish & Testing — `Person 2`

### 11.1 Motion Sickness Prevention
> **Can be done by Claude (C# script)** + **Manual (Editor adjustments)**

- [ ] Ensure no artificial locomotion (user is seated throughout)
- [ ] Lock camera rotation to head tracking only (no scripted camera movements)
- [ ] Fade transitions instead of camera cuts
- [ ] Maintain stable 72+ FPS (Quest Pro target)
- [ ] Optimize scene: occlusion culling, LOD for distant NPCs, baked lighting (already has lightmaps)

### 11.2 Build Configuration
> **Manual (Unity Editor)**

- [ ] Set up Android build target for Quest Pro
- [ ] Configure `AndroidManifest.xml` with required permissions:
  - Microphone access
  - Eye tracking permission
  - Heart rate sensor permission (if available)
- [ ] Set texture compression to ASTC
- [ ] Configure quality settings appropriate for mobile VR
- [ ] Test build and deploy to Quest Pro via USB or Meta Quest Developer Hub

### 11.3 Timing & Pacing Calibration
> **Can be done by Claude (C# script — timing configs)** + **Manual (playtesting)**

- [ ] Create `ScenarioTimingConfig.cs` (ScriptableObject):
  - Onboarding display duration
  - Task instruction display time before auto-hide
  - Talking points display duration
  - Speech detection timeout per task
  - Pause duration between task phases
  - Fade transition duration
  - NPC reaction delay ranges
- [ ] Total experience target: 7-15 minutes
- [ ] **Manual:** Playtest and adjust all timing values

### 11.4 Integration Testing
> **Manual (requires VR hardware)**

- [ ] Test complete flow: Onboarding → Task 1 → Task 2 → Task 3 → End
- [ ] Verify all NPC animations play correctly
- [ ] Verify eye gaze data is being captured
- [ ] Verify heart rate data capture (if sensor accessible)
- [ ] Verify speech detection works in VR
- [ ] Verify all audio plays with correct spatialization
- [ ] Verify data export produces valid JSON with synchronized timestamps
- [ ] Verify pause/exit functionality works at every stage
- [ ] Test both Successful and Unsuccessful paths for all 3 tasks
- [ ] Check comfort: no motion sickness, appropriate pacing, clear instructions

---

## Summary: Scripts to Create

| # | Script Name | Purpose |
|---|-------------|---------|
| 1 | `ScenarioManager.cs` | Main state machine for entire VR experience flow |
| 2 | `ScenarioEvent.cs` | Event system for timestamped scenario events |
| 3 | `SessionManager.cs` | Session lifecycle, ID, timing |
| 4 | `SessionData.cs` | Data models for all session data |
| 5 | `EventLogger.cs` | Records all events with timestamps |
| 6 | `DataExporter.cs` | Exports session data to local JSON |
| 7 | `NPCController.cs` | Base NPC behavior controller |
| 8 | `TeacherController.cs` | Teacher-specific behavior and dialogue |
| 9 | `StudentNPCGroup.cs` | Coordinated student NPC group behaviors |
| 10 | `NPCLookAt.cs` | IK-based head/eye look-at system |
| 11 | `NPCExpressionController.cs` | Facial expression changes using existing FacePicker |
| 12 | `VRUIManager.cs` | Manages VR world-space UI panels |
| 13 | `OnboardingManager.cs` | Onboarding sequence controller |
| 14 | `TaskInstructionPanel.cs` | Reusable task instruction UI |
| 15 | `AudioSpectrumUI.cs` | Audio visualizer while user speaks |
| 16 | `PauseMenu.cs` | Pause/exit functionality |
| 17 | `DialogueManager.cs` | NPC dialogue playback system |
| 18 | `DialogueLine.cs` | Dialogue data model |
| 19 | `SpeechDetector.cs` | Microphone input and voice activity detection |
| 20 | `SpeechActivityLogger.cs` | Logs speech events with timestamps |
| 21 | `EyeTrackingManager.cs` | Quest Pro eye tracking integration |
| 22 | `GazeTracker.cs` | Gaze raycasting, fixation tracking, logging |
| 23 | `GazeDataPoint.cs` | Gaze data model |
| 24 | `HeartRateCapture.cs` | Heart rate sensor integration |
| 25 | `HeartRateDataPoint.cs` | Heart rate data model |
| 26 | `BiometricSynchronizer.cs` | Shared clock for all data streams |
| 27 | `ScreenFader.cs` | Fade to black / fade in transitions |
| 28 | `SceneArrangementManager.cs` | Toggle between classroom / round table layouts |
| 29 | `VRInteractionManager.cs` | Controller interaction mode management |
| 30 | `PenInteractable.cs` | Pen grab interaction for Task 2 |
| 31 | `PaperWritingFeedback.cs` | Visual writing feedback on paper |
| 32 | `ResponseEvaluator.cs` | Evaluates user response success/failure |
| 33 | `NPCReactionOrchestrator.cs` | Triggers coordinated NPC reactions |
| 34 | `Task1Controller.cs` | Task 1 specific flow logic |
| 35 | `Task2Controller.cs` | Task 2 specific flow logic |
| 36 | `Task3Controller.cs` | Task 3 specific flow logic |
| 37 | `TrackingValidator.cs` | Verifies 6DoF tracking status |
| 38 | `ScenarioTimingConfig.cs` | ScriptableObject for all timing parameters |

---

## Manual Tasks Summary (Cannot be done by Claude — require Unity Editor / Hardware)

1. Install and configure XR packages in Unity Package Manager
2. Set up XR Plug-in Management settings (OpenXR, Meta Quest Pro profile)
3. Replace scene Camera with XR Rig and position it
4. Configure Android build settings for Quest Pro
5. Create/modify Animator Controllers for NPCs (seated, standing, teacher)
6. Assign animations to Animator states and configure transitions
7. Record or source all dialogue audio clips (TTS or voice acting)
8. Import audio clips into Unity
9. Set up round table seating arrangement in scene (position NPCs + furniture)
10. Create/import pen 3D model and paper object
11. Design UI layouts in Unity Canvas (onboarding, task panels, pause menu)
12. Configure spatial audio on AudioSource components
13. Set up Android manifest permissions
14. Build, deploy, and test on Meta Quest Pro hardware
15. Playtest and calibrate timing/pacing values
16. Source any missing NPC animations (whispering, nodding, pointing)
