# Phase 3 — Manual Steps (Unity Editor)

## Step 1: Add NPCController + NPCLookAt to Every Student NPC

For each of the 15 student NPCs (`Front Row NPCs/1-5`, `Second Row NPCs/1-5`, `Third Row NPCs/1-5`):

1. Select the NPC root object in the Hierarchy
2. Click **Add Component** > search `NPC Controller` > add it
3. Click **Add Component** > search `NPC Look At` > add it
4. In **NPC Controller**, set **NPC Name** (e.g., `FrontRow_1`)
5. In **NPC Look At**, leave **Auto Find Camera** checked — it will target the VR camera automatically

**Tip:** Multi-select all 15 NPCs (Ctrl/Cmd+click), add both components at once. Then go back and set individual names.

## Step 2: Add Components to Teacher NPC

1. Select `Adult_Female_Body_01` in the Hierarchy
2. Add these components:
   - `NPC Controller` — set **NPC Name** to `Teacher`, uncheck **Is Seated** (teacher stands)
   - `NPC Look At`
   - `Teacher Controller`
   - `Audio Source` (if not already present)
3. On the **Audio Source**:
   - **Spatial Blend:** `1` (3D audio)
   - **Play On Awake:** unchecked
   - **Min Distance:** `1`
   - **Max Distance:** `20`

## Step 3: Set Up the StudentNPCGroup Manager

1. In the Hierarchy, right-click > **Create Empty**, name it `NPCGroupManager`
2. Add Component > `Student NPC Group`
3. In the Inspector, you'll see 4 lists:
   - **Front Row NPCs:** Drag `Front Row NPCs/1` through `5` into this list
   - **Second Row NPCs:** Drag `Second Row NPCs/1` through `5` into this list
   - **Third Row NPCs:** Drag `Third Row NPCs/1` through `5` into this list
   - **Group Table NPCs:** Leave empty for now (will be set up in Phase 8 when the round table arrangement is configured)

## Step 4: Add NPCExpressionController (Optional — Only for NPCs with FacePicker)

Check which NPCs have a `FacePicker` component (from the ithappy character package):

1. Select each NPC and check if it has `FacePicker` in the Inspector
2. For NPCs that DO have `FacePicker`, also add:
   - **Add Component** > `NPC Expression Controller`
   - Set **Default Expression** to `Neutral`
3. NPCs without `FacePicker` will simply skip facial expression changes

## Step 5: Create Animator Controllers

You need to create Animator Controllers with the right parameters so the scripts can trigger animations. The available animations are in `Assets/ithappy/City_Characters/Animations/`.

### 5a: Create "Seated Student" Animator Controller

1. In the Project window, right-click `Assets/Scripts/NPC/` > **Create > Animator Controller**
2. Name it `SeatedStudentController`
3. Double-click to open the **Animator** window
4. **Add Parameters** (click the Parameters tab, then `+`):
   - `LookAtUser` — **Bool**
   - `Whisper` — **Trigger**
   - `Nod` — **Trigger**
   - `Smile` — **Trigger**
   - `TurnAway` — **Trigger**
   - `Talk` — **Trigger**
5. **Add Animation States:**
   - Drag `Adult_SitTableIdle` into the Animator as the default state (orange)
   - Drag `Adult_TalkGestureActive` → rename state to "Talk"
   - Drag `Adult_TalkGestureListen` → rename state to "Listen"
   - Drag `Adult_IdleLookAround` → rename state to "LookAround"
6. **Add Transitions:**
   - `SitTableIdle → Talk`: Condition = `Talk` trigger
   - `Talk → SitTableIdle`: Has Exit Time = true, Exit Time = 0.9
   - `SitTableIdle → LookAround`: Condition = `TurnAway` trigger
   - `LookAround → SitTableIdle`: Has Exit Time = true, Exit Time = 0.9
   - For `Nod`, `Whisper`, `Smile` — if you don't have specific clips yet, you can add them later. For now, have them transition to a short idle variation and back.
7. **Assign to all 15 student NPCs:**
   - Select each student NPC
   - In the **Animator** component, drag `SeatedStudentController` into the **Controller** field

### 5b: Create "Standing Teacher" Animator Controller

1. Create a new Animator Controller named `StandingTeacherController`
2. **Add Parameters:**
   - `Point` — **Trigger**
   - `Talk` — **Trigger**
   - `Idle` — **Trigger**
   - `LookAtUser` — **Bool**
3. **Add Animation States:**
   - Drag `Adult_TalkGestureActive` as default state → rename to "IdleTalk"
   - Drag `Adult_WaveHello` → rename to "Point" (substitute until you have a pointing anim)
   - Drag `Adult_TalkGestureListen` → rename to "Listening"
4. **Add Transitions:**
   - `IdleTalk → Point`: Condition = `Point` trigger
   - `Point → IdleTalk`: Has Exit Time = true
   - `IdleTalk → Listening`: Condition = `Idle` trigger
   - `Listening → IdleTalk`: Condition = `Talk` trigger
5. Assign to the Teacher NPC (`Adult_Female_Body_01`)

## Step 6: Obtain/Create Audio Clips

You need audio for the teacher and student dialogue. Options:

### Option A: Text-to-Speech (quickest)
1. Use a free TTS tool (Google TTS, ElevenLabs free tier, or macOS `say` command)
2. Generate these clips:
   - **Teacher lines:**
     - `teacher_introduce.wav` — "Please welcome our new student. Would you like to stand up and introduce yourself?"
     - `teacher_alright.wav` — "Alright... thank you."
     - `teacher_nice_to_meet.wav` — "Nice to meet you, thank you for sharing. Please take your seat."
     - `teacher_group_exercise.wav` — "Discuss the effects of social media on people and summarize your discussion. I'll ask someone from each group to present."
     - `teacher_present.wav` — "Each group will now present one key point from your discussion."
     - `teacher_clear.wav` — "Thank you, that was clear."
     - `teacher_take_time.wav` — "Take your time."
   - **Student lines:**
     - `student_opinion.wav` — "What's your opinion?"
     - `student_makes_sense.wav` — "That makes sense."
     - `whisper_sfx.wav` — A subtle whisper sound effect
3. Import all WAV/MP3 files into `Assets/Audio/Dialogue/`

### Option B: Skip audio for now
The `TeacherController` script handles missing audio gracefully — it will wait an estimated duration based on text length and print a warning. You can add audio clips later.

## Step 7: Assign Audio Clips to Teacher (After Creating/Importing Audio)

1. Select the Teacher NPC (`Adult_Female_Body_01`)
2. In **Teacher Controller** Inspector, drag each audio clip into the corresponding slot:
   - **Dialogue Introduce Student** ← `teacher_introduce.wav`
   - **Dialogue Alright Thank You** ← `teacher_alright.wav`
   - **Dialogue Nice To Meet You** ← `teacher_nice_to_meet.wav`
   - **Dialogue Group Exercise** ← `teacher_group_exercise.wav`
   - **Dialogue Present Key Point** ← `teacher_present.wav`
   - **Dialogue Thank You Clear** ← `teacher_clear.wav`
   - **Dialogue Take Your Time** ← `teacher_take_time.wav`

## Step 8: Assign Student Audio Clips

1. Select `NPCGroupManager` in Hierarchy
2. In **Student NPC Group** Inspector:
   - **Clip Whats Your Opinion** ← `student_opinion.wav`
   - **Clip That Makes Sense** ← `student_makes_sense.wav`
   - **Clip Whisper** ← `whisper_sfx.wav`

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | NPCController + NPCLookAt on all 15 student NPCs | [ ] |
| 2 | NPCController + NPCLookAt + TeacherController on teacher | [ ] |
| 3 | NPCGroupManager created with StudentNPCGroup, NPCs assigned | [ ] |
| 4 | NPCExpressionController on NPCs that have FacePicker | [ ] |
| 5 | SeatedStudentController Animator Controller created with parameters | [ ] |
| 6 | StandingTeacherController Animator Controller created with parameters | [ ] |
| 7 | Animator Controllers assigned to NPCs | [ ] |
| 8 | Audio clips generated/imported (or skipped for now) | [ ] |
| 9 | Audio clips assigned to TeacherController and StudentNPCGroup | [ ] |
