# Phase 5 — Manual Steps (Unity Editor)

## Step 1: Add DialogueManager and SpeechDetector to GameManager

1. Select `GameManager` in the Hierarchy
2. Add Component > `Dialogue Manager`
3. Add Component > `Speech Detector`
4. Configure **Speech Detector**:
   - **Amplitude Threshold:** `0.02` (adjust if mic is too sensitive or not sensitive enough)
   - **Silence Timeout:** `1.0` (seconds of silence before speech "ends")
   - **Log Speech Events:** checked (for debugging, uncheck later)

---

## Step 2: Create Subtitle UI (Optional — for accessibility)

1. In the Hierarchy, right-click > **UI > Canvas**, name it `SubtitleCanvas`
2. Set **Canvas** > **Render Mode:** `World Space`
3. Set **RectTransform:**
   - **Width:** `600`, **Height:** `100`
   - **Position:** Bottom of user's view (e.g., X: -0.2, Y: 0.8, Z: -5.5)
   - **Scale:** `0.002, 0.002, 0.002`
4. Add a **Panel** child with semi-transparent black background `RGBA(0, 0, 0, 180)`
5. Inside the Panel:
   - **UI > Text**, name it `SpeakerName` — **Font Size:** `14`, **Bold**, **Color:** Yellow
   - **UI > Text**, name it `SubtitleText` — **Font Size:** `18`, **Color:** White, **Alignment:** Center
6. On `GameManager`, in **Dialogue Manager** component:
   - **Subtitle Canvas** ← `SubtitleCanvas`
   - **Subtitle Text** ← `SubtitleText`
   - **Speaker Name Text** ← `SpeakerName`
7. Disable `SubtitleCanvas` (uncheck it) — it activates automatically when dialogue plays

---

## Step 3: Configure Spatial Audio on NPC AudioSources

### Teacher NPC:
1. Select `Adult_Female_Body_01`
2. It should already have an **Audio Source** from Phase 3 setup
3. Verify these settings:
   - **Spatial Blend:** `1` (fully 3D)
   - **Min Distance:** `1`
   - **Max Distance:** `20`
   - **Rolloff Mode:** `Logarithmic` (default — sounds natural)
   - **Play On Awake:** unchecked

### Student NPCs (for whisper/dialogue):
Audio sources are added automatically by the `StudentNPCGroup` script at runtime when needed. No manual setup required.

---

## Step 4: Add Ambient Classroom Audio (Optional)

1. In the Hierarchy, right-click > **Create Empty**, name it `AmbientAudio`
2. Add Component > **Audio Source**
3. Configure:
   - **Audio Clip:** Import a subtle classroom ambient sound (murmur, air conditioning hum)
   - **Spatial Blend:** `0` (2D — ambient fills the whole space)
   - **Loop:** checked
   - **Volume:** `0.1` (very subtle background)
   - **Play On Awake:** checked
4. If you don't have an ambient clip, skip this — it's optional

---

## Step 5: Import Audio Files (Can Do Later)

When you're ready to add audio, import files into `Assets/Audio/`:

```
Assets/Audio/
  Dialogue/
    teacher_introduce.wav
    teacher_alright.wav
    teacher_nice_to_meet.wav
    teacher_group_exercise.wav
    teacher_present.wav
    teacher_clear.wav
    teacher_take_time.wav
    student_opinion.wav
    student_makes_sense.wav
  SFX/
    whisper.wav
  Ambient/
    classroom_ambient.wav
```

After importing, assign clips to `TeacherController` and `StudentNPCGroup` as described in Phase 3 manual steps.

**Quick TTS option (macOS):** Run these in Terminal to generate placeholder audio:
```bash
say -o teacher_introduce.aiff "Please welcome our new student. Would you like to stand up and introduce yourself?"
say -o teacher_alright.aiff "Alright, thank you."
say -o teacher_nice_to_meet.aiff "Nice to meet you, thank you for sharing. Please take your seat."
say -o teacher_group_exercise.aiff "Discuss the effects of social media on people and summarize your discussion. I'll ask someone from each group to present."
say -o teacher_present.aiff "Each group will now present one key point from your discussion."
say -o teacher_clear.aiff "Thank you, that was clear."
say -o teacher_take_time.aiff "Take your time."
say -o student_opinion.aiff "What's your opinion?"
say -o student_makes_sense.aiff "That makes sense."
```
Then drag the `.aiff` files into `Assets/Audio/Dialogue/` in Unity.

---

## Checklist Summary

| # | Task | Status |
|---|------|--------|
| 1 | DialogueManager + SpeechDetector added to GameManager | [ ] |
| 2 | SubtitleCanvas created and wired to DialogueManager (optional) | [ ] |
| 3 | Teacher AudioSource configured with 3D spatial audio | [ ] |
| 4 | Ambient classroom audio added (optional) | [ ] |
| 5 | Audio files imported and assigned (can do later) | [ ] |
