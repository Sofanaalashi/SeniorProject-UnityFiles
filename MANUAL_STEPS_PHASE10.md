# Phase 10 — Manual Steps (Unity Editor)

## Overview

Phase 10 adds the Success/Failure Evaluation System. This is the brain that decides whether the user's response to each task was "Successful" or "Unsuccessful," and then tells the NPCs how to react accordingly.

**Good news:** All the scripts for Phase 10 are already fully written and integrated into the Task Controllers. The work here is adding the components to GameObjects in Unity and wiring up references.

**Scripts involved:**
- `ResponseEvaluator.cs` — Decides success/failure based on speech detection
- `NPCReactionOrchestrator.cs` — Tells teacher + students how to react based on the result

---

## Step 1: Add ResponseEvaluator to GameManager

1. In the **Hierarchy** panel, select `GameManager`
2. In the **Inspector** panel, click **Add Component**
3. Type `Response Evaluator` and select it
4. You should now see the component with these settings:
   - **Min Speech Duration:** `3` (user must speak for at least 3 seconds to count as "Successful")
   - **Response Timeout:** `30` (if user doesn't speak for 30 seconds, it's marked "Unsuccessful")

**Optional tuning (can adjust later after testing):**
- If 3 seconds feels too long, try `2`
- If 30 seconds timeout feels too short, try `45`
- You can change these values any time in the Inspector without touching code

---

## Step 2: Add NPCReactionOrchestrator to GameManager

1. Select `GameManager` in the Hierarchy
2. Click **Add Component**
3. Type `NPC Reaction Orchestrator` and select it
4. In the Inspector, you will see two fields to fill:
   - **Teacher** — drag the Teacher NPC from the Hierarchy into this slot
   - **Student Group** — drag `NPCGroupManager` from the Hierarchy into this slot

### How to find the Teacher NPC:
1. In the Hierarchy, look for the NPC that represents the teacher (likely named something like `Teacher` or the character standing at the front of the classroom)
2. Click on it and check the Inspector — it should already have a `TeacherController` component (added in a previous phase)
3. Drag that GameObject into the **Teacher** slot

### How to find the StudentNPCGroup:
1. In the Hierarchy, find `NPCGroupManager` — this GameObject already has the `Student NPC Group` script on it
2. Drag `NPCGroupManager` into the **Student Group** slot on NPCReactionOrchestrator

---

## Step 3: Configure NPCGroupManager NPC Lists

This is the most important step. The `Student NPC Group` component on `NPCGroupManager` needs to know which NPCs are in which row, so it can trigger the right reactions.

1. Select `NPCGroupManager` in the Hierarchy (it has the `Student NPC Group` component)
2. In the Inspector, you will see four lists:
   - **Front Row NPCs** — students in the first row of the classroom
   - **Second Row NPCs** — students in the second row
   - **Third Row NPCs** — students in the third row
   - **Group Table NPCs** — the 4 students at the round table (used in Task 2)

3. For each list, set the **Size** to the number of NPCs in that group
4. Drag each student NPC from the Hierarchy into the corresponding Element slot

### Which NPCs go where:
- **Front Row NPCs:** The ~5 student NPCs sitting in the front row of the classroom
- **Second Row NPCs:** The ~5 student NPCs in the middle row
- **Third Row NPCs:** The ~5 student NPCs in the back row
- **Group Table NPCs:** The 4 student NPCs sitting at the round table in `RoundTableArrangement`

### Important: Each student NPC needs an NPCController component
Before dragging NPCs into the lists, make sure each student NPC has the `NPCController` component:
1. Click on a student NPC in the Hierarchy
2. Check the Inspector for `NPCController`
3. If it's missing, click **Add Component** > type `NPC Controller` > select it
4. In the NPCController settings:
   - **NPC Name:** Give it a name (e.g., "Student_Front_1")
   - **Is Seated:** Check this box (all students are seated)
5. Repeat for all student NPCs

---

## Step 4: Add NPCController and NPCLookAt to the Teacher

If the Teacher NPC doesn't already have these:

1. Select the Teacher NPC in the Hierarchy
2. Check if it has `NPCController` — if not, **Add Component** > `NPC Controller`
   - **Is Seated:** Uncheck (teacher stands)
3. Check if it has `NPCLookAt` — if not, **Add Component** > `NPC Look At`

---

## Step 5: Add Audio Clips to NPCGroupManager (For Reactions)

The `Student NPC Group` component on `NPCGroupManager` plays audio during NPC reactions. You need to assign audio clips:

1. Select `NPCGroupManager` in the Hierarchy
2. In the Inspector, find the **Audio** section with three slots:
   - **Clip Whats Your Opinion** — a student voice saying "What's your opinion?"
   - **Clip That Makes Sense** — a student voice saying "That makes sense"
   - **Clip Whisper** — a quiet whispering sound effect

### If you don't have audio clips yet:
- You can leave these empty for now — the system will still work, just without audio
- To generate them later, use a free TTS service (like Google TTS or ElevenLabs free tier):
  - Generate: "What's your opinion?" (casual, friendly tone)
  - Generate: "That makes sense" (agreeable tone)
  - Find or generate a short whisper sound effect
- Import the audio files: drag them into `Assets/Audio/` in the Project panel
- Then drag them into the corresponding slots

---

## Step 6: Add Audio Clips to TeacherController

1. Select the Teacher NPC in the Hierarchy
2. Find the `TeacherController` component in the Inspector
3. You will see these audio clip slots:
   - **Dialogue Introduce Student** — "Please welcome our new student. Would you like to stand up and introduce yourself?"
   - **Dialogue Alright Thank You** — "Alright... thank you."
   - **Dialogue Nice To Meet You** — "Nice to meet you, thank you for sharing. Please take your seat."
   - **Dialogue Group Exercise** — "Discuss the effects of social media on people and summarize your discussion. I'll ask someone from each group to present."
   - **Dialogue Present Key Point** — "Each group will now present one key point from your discussion."
   - **Dialogue Thank You Clear** — "Thank you, that was clear."
   - **Dialogue Take Your Time** — "Take your time."

### If you don't have audio clips yet:
- The system will still work without them — the teacher will "speak" silently for an estimated duration based on text length
- Generate them using TTS when ready and drag them into the slots

---

## Step 7: Add NPCExpressionController to Student NPCs (Optional but Recommended)

This makes student faces change expression during reactions. For example, when the user gives a successful response, some NPCs will smile. When unsuccessful, they stay neutral. Without this component, the NPC faces won't change — everything else still works, but it looks less realistic.

### Which NPCs need this:
- **Priority 1 (do these first):** The front row students — they are closest to the user and most visible
- **Priority 2:** The 4 group table NPCs inside `RoundTableArrangement` — the user sits with them during Task 2
- **Priority 3 (optional):** Second and third row students — less visible, skip if short on time

### How to check if an NPC supports face expressions:
1. Click on a student NPC in the Hierarchy
2. Look in the Inspector — if you see a `FacePicker` component (either on the NPC itself or on one of its children), it supports expressions
3. If there is no `FacePicker`, skip that NPC — the component won't do anything on it

### How to add it:
1. Select a student NPC that has `FacePicker`
2. In the Inspector, click **Add Component**
3. Type `NPC Expression Controller` and select it
4. Set these values in the Inspector:
   - **Default Expression:** `Neutral`
   - **Expression Duration:** `3` (when an NPC smiles, it lasts 3 seconds then goes back to neutral)
   - **Auto Revert To Default:** Check this box (so expressions don't get stuck)
5. Repeat for each NPC you want to have face reactions

---

## Step 8: Add AudioSource to Student NPCs That Speak

Some NPCs play audio clips (whisper, "What's your opinion?", "That makes sense"). They need an AudioSource:

1. For the **first NPC in the Group Table NPCs list** (the one who asks "What's your opinion?"):
   - Select it in the Hierarchy
   - **Add Component** > `Audio Source`
   - Set **Spatial Blend** to `1` (full 3D audio)
   - Uncheck **Play On Awake**

2. For the **second NPC in the Group Table NPCs list** (the one who says "That makes sense"):
   - Same setup: Add `Audio Source`, Spatial Blend = 1, uncheck Play On Awake

**Note:** The code will auto-add AudioSource components at runtime if they're missing, so this step is optional. But adding them manually gives you more control over audio settings.

---

## Step 9: Verify Task Controllers Are Wired

The Task Controllers (Task1, Task2, Task3) are on `ScenarioFlowManager`. Verify they have their references:

1. Select `ScenarioFlowManager` in the Hierarchy
2. Find **Task1Controller** in the Inspector:
   - **Teacher** ← should reference the Teacher NPC
   - **Task Panel** ← should reference the TaskInstructionPanel
   - **Audio Spectrum** ← should reference the AudioSpectrumUI
3. Find **Task2Controller**:
   - Same references as Task1
4. Find **Task3Controller**:
   - Same references as Task1

If any of these are empty (showing "None"), drag the correct objects from the Hierarchy.

---

## Step 10: Test the Evaluation System

### Quick Test in Editor (Play Mode):

1. Press **Play** in Unity
2. Go through the onboarding and start the scenario
3. When Task 1 starts (teacher asks you to introduce yourself):
   - **To test Successful path:** Speak into your microphone for 3+ seconds
   - **To test Unsuccessful path:** Stay silent for 30 seconds (or until timeout)
4. Watch the Console window (Window > General > Console):
   - You should see: `[ResponseEvaluator] Successful — duration=X.Xs` or `[ResponseEvaluator] Unsuccessful — speechDetected=False...`
   - You should see NPC reaction logs from the orchestrator
5. Observe the NPCs:
   - **Successful:** Teacher says "Nice to meet you..." + some students smile/nod
   - **Unsuccessful:** Awkward pause + teacher says "Alright... thank you" + students look away

### If you can't test with a microphone:
- The system will timeout after 30 seconds and trigger the "Unsuccessful" path
- This is fine for verifying the NPC reaction flow works

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | ResponseEvaluator added to GameManager | [ ] |
| 2 | NPCReactionOrchestrator added to GameManager with Teacher + StudentGroup refs | [ ] |
| 3 | NPCGroupManager NPC lists populated (front/second/third row + group table) | [ ] |
| 4 | Each student NPC has NPCController component | [ ] |
| 5 | Teacher NPC has NPCController + NPCLookAt | [ ] |
| 6 | Audio clips assigned to NPCGroupManager (or left empty for now) | [ ] |
| 7 | Audio clips assigned to TeacherController (or left empty for now) | [ ] |
| 8 | NPCExpressionController added to key student NPCs (at least front row) | [ ] |
| 9 | Task Controllers verified with correct references | [ ] |
| 10 | Tested in Play mode — evaluation logs appear in Console | [ ] |
