# Phase 8 — Manual Steps (Unity Editor)

## Overview

Phase 8 handles scene transitions (fade to black) and arrangement switching (classroom ↔ round table). The scripts (`ScreenFader.cs` and `SceneArrangementManager.cs`) were already created in Phase 6. The scene objects (`FadeCanvas`, `FadeImage`, `ClassroomArrangement`, `RoundTableArrangement`, seat positions) also already exist.

**What's left:** Creating the 4 round table student NPCs and verifying all wiring is correct.

---

## Step 1: Verify ScreenFader is Wired (Already Done — Just Check)

1. Press Play is stopped (not in Play mode)
2. In the Hierarchy, find and select `FadeCanvas`
3. In the Inspector, find the **Screen Fader** component
4. Verify:
   - **Fade Image** → should reference `FadeImage` (not empty/None)
   - **Fade Canvas** → should reference `FadeCanvas` itself (not empty/None)
   - **Default Fade Duration:** `1.5`
5. If either reference says `None`, drag the correct object from the Hierarchy into that slot

---

## Step 2: Verify SceneArrangementManager is Wired (Already Done — Just Check)

1. Select `GameManager` in the Hierarchy
2. Find the **Scene Arrangement Manager** component
3. Verify these references are NOT empty:
   - **Classroom Arrangement** → `ClassroomArrangement`
   - **Round Table Arrangement** → `RoundTableArrangement`
   - **Classroom Seat Position** → `ClassroomSeatPosition`
   - **Round Table Seat Position** → `RoundTableSeatPosition`
   - **XR Rig** → `XR Origin (VR)`
4. If any says `None`, drag the correct object from the Hierarchy into that slot

---

## Step 3: Create the 4 Round Table Student NPCs

This is the main work for Phase 8. You need 4 student characters seated around the round table for Task 2.

### 3a: Find the character prefabs

1. In the **Project** window (bottom panel), navigate to:
   `Assets/ithappy/City_Characters/Prefabs/Adult/`
2. You'll see two folders: `Adult Female` and `Adult Male`
3. The base body prefabs you need are named `Adult_*_Body_##` — these are the full character models:
   - `Adult_Female_Body_02.prefab`
   - `Adult_Male_Body_01.prefab`
   - `Adult_Female_Body_03.prefab`
   - `Adult_Male_Body_02.prefab`

   (You can pick any 4 — mix of male/female looks more natural)

### 3b: Add NPCs to the Round Table

1. In the Hierarchy, find `RoundTableArrangement` and click the **arrow** to expand it
   - If it's grayed out (disabled), that's OK — you can still add children to it
2. **Enable it temporarily:** Check the checkbox next to `RoundTableArrangement` in the Inspector so you can see it in the Scene view
3. For each of the 4 characters:
   - Drag the prefab from the Project window into `RoundTableArrangement` in the Hierarchy (so it becomes a child)
   - Rename it: `GroupStudent_1`, `GroupStudent_2`, `GroupStudent_3`, `GroupStudent_4`
4. You should now see the 4 characters appear in the Scene view (they may be overlapping — we'll position them next)

### 3c: Position NPCs Around the Table

1. Find `TeamWork Tables` inside `RoundTableArrangement` (or move one of the TeamWork Tables into it if there isn't one already)
   - If neither TeamWork Table is inside RoundTableArrangement:
     - Select `TeamWork Tables (1)` in the Hierarchy
     - Drag it into `RoundTableArrangement` to make it a child
2. In the **Scene view**, position each student around the table:
   - Select `GroupStudent_1` → use the **Move tool** (shortcut: **W**) to place them at one side of the table
   - Select `GroupStudent_2` → place them at the opposite side
   - Select `GroupStudent_3` → place them at the third side
   - Select `GroupStudent_4` → place them at the fourth side
   - Leave **one side empty** — that's where the user (XR Rig) will sit
3. **Rotate** each NPC to face the center of the table:
   - Select the NPC → use the **Rotate tool** (shortcut: **E**)
   - Rotate the Y axis so the character faces the table center
4. Make sure `RoundTableSeatPosition` is at the empty seat (where the user sits), facing the table

**Positioning Tip:** You don't need exact coordinates. Just visually place them so they look like they're seated at a round table with one empty seat for the user.

### 3d: Add Required Components to Each Round Table NPC

For each of the 4 NPCs (`GroupStudent_1` through `GroupStudent_4`):

1. Select the NPC in the Hierarchy
2. Add these components (Add Component > search by name):
   - `NPC Controller` — set **NPC Name** (e.g., `GroupStudent_1`), check **Is Seated**
   - `NPC Look At` — leave **Auto Find Camera** checked
   - `NPCTag` — set **Display Name** (e.g., `GroupStudent_1`)
   - `Capsule Collider` — set **Center Y:** `0.8`, **Radius:** `0.3`, **Height:** `1.2`
3. If the NPC has an **Animator** component (it should from the prefab), assign the `SeatedStudentController` animator controller:
   - In the **Animator** component, find the **Controller** field
   - Drag `Assets/Scripts/NPC/SeatedStudentController` into it
   - If you haven't created this animator controller yet (Phase 3), leave it as is for now

**Tip:** Multi-select all 4 NPCs (Ctrl/Cmd+click each), then Add Component to add them all at once. Go back individually to set names.

---

## Step 4: Assign Round Table NPCs to StudentNPCGroup

1. Select `NPCGroupManager` in the Hierarchy
2. Find the **Student NPC Group** component in the Inspector
3. Find the **Group Table NPCs** list
4. Set the list **Size** to `4`
5. Drag each NPC into the list:
   - Element 0 ← `GroupStudent_1`
   - Element 1 ← `GroupStudent_2`
   - Element 2 ← `GroupStudent_3`
   - Element 3 ← `GroupStudent_4`

---

## Step 5: Disable RoundTableArrangement

1. Select `RoundTableArrangement` in the Hierarchy
2. **Uncheck** the checkbox next to its name in the Inspector
3. This hides the round table setup — the script will enable it during Task 2

This is important: the classroom should be visible at the start, and the round table should be hidden.

---

## Step 6: Verify ClassroomArrangement Contains the Right Objects

1. Select `ClassroomArrangement` in the Hierarchy and expand it
2. Confirm these are inside it (as children):
   - `ClassRoom02` (the room environment)
   - `Front Row NPCs`
   - `Second Row NPCs`
   - `Third Row NPCs`
   - The Teacher NPC
   - `ClassroomSeatPosition`
3. Confirm these are **NOT** inside it (should be at root level):
   - `XR Origin (VR)`
   - `GameManager`
   - `NPCGroupManager`
   - `ScenarioFlowManager`
   - `FadeCanvas`
   - All other canvases and manager objects

---

## Step 7: Test the Fade Transition

1. Press **Play**
2. Go through onboarding and start the scenario
3. Watch for Task 1 to complete (speak into your mic, or wait 30 seconds for timeout)
4. After Task 1 reactions finish, you should see:
   - Screen fades to **black**
   - (While black) Scene switches from classroom to round table
   - Screen fades back **in** to show the round table with 4 NPCs
5. Check the Console for:
   - `[ScreenFader] FadeStarted FadeOut`
   - `[SceneArrangementManager] Switched to Round Table layout.`
   - `[ScreenFader] FadeCompleted FadeIn`

If the fade doesn't work, check that `FadeCanvas` is **enabled** in the Hierarchy and `FadeImage` has alpha = 0.

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | ScreenFader verified — FadeImage and FadeCanvas wired | [ ] |
| 2 | SceneArrangementManager verified — all 5 references wired | [ ] |
| 3 | 4 round table NPCs created from character prefabs | [ ] |
| 4 | Round table NPCs positioned around table with one empty seat | [ ] |
| 5 | NPCController + NPCLookAt + NPCTag + Collider on each round table NPC | [ ] |
| 6 | Round table NPCs assigned to StudentNPCGroup > Group Table NPCs | [ ] |
| 7 | RoundTableArrangement disabled (unchecked) | [ ] |
| 8 | ClassroomArrangement contents verified | [ ] |
| 9 | Fade transition tested in Play mode | [ ] |
