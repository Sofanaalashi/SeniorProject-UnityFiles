# Phase 6 — Manual Steps (Unity Editor)

## Step 1: Create the ScenarioFlowManager GameObject

1. Open the scene **"VR Senior Project Scenario"** in Unity
2. In the Hierarchy, right-click > **Create Empty**, name it `ScenarioFlowManager`
3. Add these components (Add Component > search by name):
   - `Task1 Controller`
   - `Task2 Controller`
   - `Task3 Controller`
   - `Session End Controller`
   - `Response Evaluator`
   - `NPC Reaction Orchestrator`

---

## Step 2: Create the ScreenFader (Fade to Black System)

1. In the Hierarchy, right-click > **UI > Canvas**, name it `FadeCanvas`
2. Set the Canvas settings:
   - **Render Mode:** `Screen Space - Overlay`
   - Check **Override Sorting** and leave **Sorting Bucket Normalized** at `0` (Screen Space - Overlay already renders on top of 3D content)
3. Inside `FadeCanvas`, right-click > **UI > Image**, name it `FadeImage`
4. Configure `FadeImage`:
   - **RectTransform:** Click the anchor preset dropdown (square icon), hold **Alt** and click the **bottom-right stretch** option (fills the entire canvas)
   - **Color:** Black `RGBA(0, 0, 0, 0)` — alpha must be `0` (transparent at start)
   - **Raycast Target:** unchecked
5. Select `FadeCanvas`, click **Add Component** > `Screen Fader`
6. In the **Screen Fader** Inspector:
   - **Fade Image** ← drag `FadeImage` here
   - **Fade Canvas** ← drag `FadeCanvas` here (or it auto-finds itself)
   - **Default Fade Duration:** `1.5`

**Note for VR:** If `Screen Space - Overlay` doesn't work well in VR, change to `Screen Space - Camera` and assign the Main Camera. If using Meta SDK's OVRScreenFade, you can skip this step and integrate that instead.

---

## Step 3: Set Up Scene Arrangements (Classroom + Round Table)

This is the most important manual step. You need two "arrangements" in the same scene.

### 3a: Create the Classroom Arrangement Container

1. In the Hierarchy, find all the objects that belong to the **classroom layout** (student desk rows, the 15 student NPCs in rows, the teacher, the whiteboard, etc.)
2. Create an **Empty GameObject**, name it `ClassroomArrangement`
3. Drag all the classroom layout objects into `ClassroomArrangement` as children
   - Front Row NPCs (1-5)
   - Second Row NPCs (1-5)
   - Third Row NPCs (1-5)
   - Teacher NPC
   - Desks/Chairs
   - Whiteboard, podium, etc.
4. **Important:** Do NOT move these inside this container — they must stay at root level:
   - `XR Rig` / `XR Origin`
   - `GameManager`
   - `NPCGroupManager`
   - `ScenarioFlowManager`
   - `FadeCanvas`
   - Any other manager objects

   These need to stay active when the classroom arrangement is disabled during Task 2.

### 3b: Create the Round Table Arrangement Container

1. Create an **Empty GameObject**, name it `RoundTableArrangement`
2. Inside it, set up a round table area:
   - Use one of the existing `TeamWork Tables` objects (or duplicate one)
   - Position **4 student NPC copies** around the table (seated):
     - You can duplicate 4 existing student NPCs, or create new empty GameObjects and add the character prefabs from `Assets/ithappy/City_Characters/Prefabs/`
     - Name them `GroupStudent_1`, `GroupStudent_2`, `GroupStudent_3`, `GroupStudent_4`
     - Add components: `NPC Controller`, `NPC Look At` (same as Phase 3 setup)
   - Leave one seat empty for the user (the XR Rig will be moved here)
3. Disable `RoundTableArrangement` for now (uncheck it in the Inspector)

### 3c: Create Seat Position Markers

1. Inside `ClassroomArrangement`, create an **Empty GameObject** named `ClassroomSeatPosition`
   - Position it where the user's desk/chair is in the classroom
   - This is where the XR Rig will be during Tasks 1 and 3
2. Inside `RoundTableArrangement`, create an **Empty GameObject** named `RoundTableSeatPosition`
   - Position it at the empty seat around the round table
   - This is where the XR Rig will be during Task 2

### 3d: Wire Up SceneArrangementManager

1. Select `GameManager` in the Hierarchy (or create a new Empty if it doesn't exist)
2. Add Component > `Scene Arrangement Manager`
3. In the Inspector:
   - **Classroom Arrangement** ← drag `ClassroomArrangement`
   - **Round Table Arrangement** ← drag `RoundTableArrangement`
   - **Classroom Seat Position** ← drag `ClassroomSeatPosition`
   - **Round Table Seat Position** ← drag `RoundTableSeatPosition`
   - **XR Rig** ← drag your XR Origin / XR Rig object

---

## Step 4: Wire Up the Task Controllers

### 4a: Task1Controller

1. Select `ScenarioFlowManager` in the Hierarchy
2. In the **Task1 Controller** Inspector:
   - **Teacher** ← drag the Teacher NPC (`Adult_Female_Body_01`)
   - **Task Panel** ← drag the Task Instruction Panel object (created in Phase 4)
   - **Audio Spectrum** ← drag the Audio Spectrum UI object (created in Phase 4)

### 4b: Task2Controller

1. In the **Task2 Controller** Inspector:
   - **Teacher** ← drag the Teacher NPC
   - **Task Panel** ← drag the Task Instruction Panel object
   - **Audio Spectrum** ← drag the Audio Spectrum UI object

### 4c: Task3Controller

1. In the **Task3 Controller** Inspector:
   - **Teacher** ← drag the Teacher NPC
   - **Task Panel** ← drag the Task Instruction Panel object
   - **Audio Spectrum** ← drag the Audio Spectrum UI object

### 4d: NPCReactionOrchestrator

1. In the **NPC Reaction Orchestrator** Inspector:
   - **Teacher** ← drag the Teacher NPC
   - **Student Group** ← drag the `NPCGroupManager` object (created in Phase 3)

---

## Step 5: Wire Up the Session End UI

1. In the Hierarchy, right-click > **UI > Canvas**, name it `SessionCompleteCanvas`
2. Set **Render Mode:** `World Space`
3. Set **RectTransform:**
   - **Width:** `800`, **Height:** `400`
   - **Position:** In front of user (e.g., X: 0, Y: 1.5, Z: 2)
   - **Scale:** `0.002, 0.002, 0.002`
4. Add a **Panel** child with semi-transparent background `RGBA(0, 0, 0, 200)`
5. Inside the Panel:
   - Add **UI > Text**, name it `CompletionMessage` — **Font Size:** `24`, **Color:** White, **Alignment:** Center
   - Add **UI > Text**, name it `SessionSummary` — **Font Size:** `18`, **Color:** Light Gray, **Alignment:** Center
6. Disable `SessionCompleteCanvas` (uncheck it in Inspector)
7. Select `ScenarioFlowManager`, in **Session End Controller** Inspector:
   - **Session Complete Canvas** ← drag `SessionCompleteCanvas`
   - **Completion Message Text** ← drag `CompletionMessage`
   - **Session Summary Text** ← drag `SessionSummary`

---

## Step 6: Update StudentNPCGroup with Round Table NPCs

1. Select `NPCGroupManager` in the Hierarchy
2. In the **Student NPC Group** Inspector, find the **Group Table NPCs** list
3. Drag the 4 round table student NPCs (`GroupStudent_1` through `GroupStudent_4`) into this list
4. Make sure each of these NPCs has `NPC Controller` and `NPC Look At` components

---

## Step 7: Verify the GameManager Has All Required Components

Select `GameManager` in the Hierarchy and confirm it has:
- `Scenario Manager`
- `Session Manager`
- `Event Logger`
- `Data Exporter`
- `Dialogue Manager`
- `Speech Detector`
- `Scene Arrangement Manager` (added in Step 3d)

If any are missing, add them via **Add Component**.

---

## Step 8: Test the Full Flow in Editor

1. Press **Play** in the Unity Editor
2. The onboarding screen should appear first
3. Complete the speech check and press Start
4. The scenario should flow:
   - **Task 1:** Teacher introduces → instruction panel appears → audio spectrum shows → wait for speech → NPC reactions → teacher responds
   - **Transition:** Teacher announces group work → fade to black → switch to round table → fade in
   - **Task 2:** Group discusses → student asks "What's your opinion?" → audio spectrum → wait for speech → peer responds
   - **Task 3:** Fade back to classroom → teacher announces presentations → all NPCs look at user → audio spectrum → wait for speech → NPC reactions → teacher responds
   - **End:** Fade to black → "Session Complete" UI → data exported

**Quick Testing Tip:** Since you won't have a real microphone response in the Editor, the tasks will timeout after 30 seconds and evaluate as "Unsuccessful". This is normal — the unsuccessful path still demonstrates the full flow.

**To test the Successful path:** Speak into your computer microphone while testing. The speech detector will pick it up.

---

## Step 9: Adjust Timing Values (Optional — Do After First Playthrough)

On `ScenarioFlowManager`, you can tweak these in the Inspector:

| Component | Field | Default | What It Does |
|-----------|-------|---------|--------------|
| Task1 Controller | Talking Points Delay | 0.5s | Delay before instruction panel shows |
| Task2 Controller | Fade Duration | 1.5s | Length of fade to/from black |
| Task2 Controller | Group Discussion Duration | 5s | How long NPCs discuss before asking user |
| Task3 Controller | Fade Duration | 1.5s | Length of fade transitions |
| Response Evaluator | Min Speech Duration | 3s | Minimum speech for "Successful" |
| Response Evaluator | Response Timeout | 30s | Max wait before "Unsuccessful" |
| Session End Controller | Fade Out Duration | 2s | Final fade to black |

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | ScenarioFlowManager created with Task1/2/3 + SessionEnd controllers | [ ] |
| 2 | ScreenFader canvas and image created and wired | [ ] |
| 3 | ClassroomArrangement container created with all classroom objects | [ ] |
| 4 | RoundTableArrangement container created with table + 4 NPCs | [ ] |
| 5 | Seat position markers created for both arrangements | [ ] |
| 6 | SceneArrangementManager added and wired to arrangements + XR Rig | [ ] |
| 7 | Task controllers wired to Teacher, TaskPanel, AudioSpectrum | [ ] |
| 8 | NPCReactionOrchestrator wired to Teacher and StudentNPCGroup | [ ] |
| 9 | SessionCompleteCanvas created and wired to SessionEndController | [ ] |
| 10 | Group Table NPCs assigned in StudentNPCGroup | [ ] |
| 11 | GameManager has all required manager components | [ ] |
| 12 | Full flow tested in Editor (Play mode) | [ ] |
