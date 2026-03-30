# Execution Plan — Final 2-3 Days

## Project: VR Diagnostic Support System for Mental Health

---

## 1. Can We Use Mock Data?

**YES — and you should.**

### Reasoning:
- The Unity VR app already exports a complete JSON file with all biometric data (gaze, heart rate, speech, events, task results)
- Waiting for real headset data before building the database and dashboard **wastes 1-2 days** of parallel work time
- The data schema is already finalized in code — it will not change
- HeartRateCapture.cs already has a built-in simulation mode that generates realistic fake heart rate data
- You can generate a mock JSON file right now and hand it to the backend/dashboard team immediately

### What to do:
1. Run the VR scenario in the Editor with the XR Device Simulator (or on the Quest Pro)
2. Complete one full session (speak during tasks so you get "Successful" results)
3. The exported JSON file IS your mock data — it has real speech data from your mic and simulated heart rate
4. Give this JSON file to the backend team TODAY — they can start building immediately

---

## 2. What Can Be Done in Parallel

These 4 workstreams are **independent** and can be developed at the same time by different team members:

### Stream A: Unity VR (Person 2 — you)
- Complete Phase 10 manual wiring (if not done)
- Test on Quest Pro headset
- Collect real session data (JSON export)
- Fix any bugs found during testing

### Stream B: Database / Storage (Backend person)
- Create the database schema based on the JSON format below
- Build import script to read JSON files into the database
- Can start immediately with mock JSON data
- No dependency on Unity being finished

### Stream C: Dashboard / Reporting (Frontend/web person)
- Build therapist dashboard that reads from the database
- Display session summary, task results, gaze patterns, heart rate timeline
- Can start immediately with mock data
- No dependency on Unity or database being finished (use mock JSON directly)

### Stream D: Data Validation & Filtering (Can be done by backend person)
- Validate incoming JSON (check required fields exist, timestamps are sequential)
- Filter outliers (impossible heart rate values, gaze data gaps)
- Can be a simple Python/Node script that runs before database import

### Dependency Map:
```
Unity VR (Stream A) ──exports JSON──> Data Validation (Stream D) ──> Database (Stream B) ──> Dashboard (Stream C)

BUT: Streams B, C, D can ALL start NOW using mock data.
Only the final integration requires real data from Stream A.
```

---

## 3. Step-by-Step Execution Plan

### Day 1 (Today)

| Time | Stream A (Unity VR) | Stream B (Database) | Stream C (Dashboard) |
|------|-------------------|--------------------|--------------------|
| Morning | Generate mock JSON by running one session in Editor | Create database tables matching the JSON schema | Start dashboard layout with mock JSON |
| Morning | Share the JSON file with ALL team members | Build JSON import script | Display session summary page |
| Afternoon | Test on Quest Pro headset | Test import with mock JSON | Display task results (success/failure) |
| Afternoon | Fix any bugs | Add basic data validation | Display heart rate timeline chart |
| End of day | Have 2-3 real session JSON files exported | Database accepts and stores session data | Dashboard shows data from mock JSON |

### Day 2

| Time | Stream A (Unity VR) | Stream B (Database) | Stream C (Dashboard) |
|------|-------------------|--------------------|--------------------|
| Morning | Collect 3-5 real test sessions on Quest Pro | Import real JSON files from Unity | Connect dashboard to database |
| Afternoon | Final bug fixes | Verify data integrity | Display gaze data / speech timeline |
| End of day | Unity VR is complete and tested | Database has real data | Dashboard shows real session data |

### Day 3 (If Available)

| Task | Who |
|------|-----|
| End-to-end integration test | Everyone together |
| Run full demo: VR session → JSON export → import to DB → view on dashboard | Everyone |
| Fix any integration issues | Whoever owns the broken part |
| Prepare project presentation / demo | Everyone |

---

## 4. Data Format — JSON Schema for Backend Team

**Give this to your backend team right now.** This is the exact format that Unity exports.

### Example JSON File:

```json
{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "startTime": "2026-03-31T10:30:00Z",
    "endTime": "2026-03-31T10:42:15Z",
    "durationSeconds": 735.0,
    "scenarioEvents": [
        {
            "timestamp": 5.2,
            "eventType": 9,
            "scenarioState": 1,
            "details": "Scenario started"
        },
        {
            "timestamp": 12.8,
            "eventType": 0,
            "scenarioState": 2,
            "details": "Task1_IntroduceYourself"
        },
        {
            "timestamp": 45.3,
            "eventType": 3,
            "scenarioState": 3,
            "details": "Task1_Successful"
        },
        {
            "timestamp": 50.1,
            "eventType": 6,
            "scenarioState": 4,
            "details": "Task1_Response -> Task2_Transition"
        }
    ],
    "gazeData": [
        {
            "timestamp": 12.9,
            "gazeOrigin": { "x": 0.0, "y": 1.6, "z": -7.15 },
            "gazeDirection": { "x": 0.1, "y": -0.05, "z": 0.99 },
            "hitTarget": "TeacherNPC",
            "fixationDuration": 2.3
        },
        {
            "timestamp": 15.2,
            "gazeOrigin": { "x": 0.0, "y": 1.6, "z": -7.15 },
            "gazeDirection": { "x": -0.3, "y": 0.0, "z": 0.95 },
            "hitTarget": "Student_Front_2",
            "fixationDuration": 0.8
        }
    ],
    "heartRateData": [
        {
            "timestamp": 5.0,
            "heartRate": 72,
            "confidence": 0.5
        },
        {
            "timestamp": 6.0,
            "heartRate": 75,
            "confidence": 0.5
        },
        {
            "timestamp": 12.8,
            "heartRate": 82,
            "confidence": 0.5
        },
        {
            "timestamp": 45.0,
            "heartRate": 88,
            "confidence": 0.5
        }
    ],
    "speechData": [
        {
            "timestamp": 25.0,
            "eventType": "start",
            "amplitude": 0.15,
            "duration": 0.0
        },
        {
            "timestamp": 31.5,
            "eventType": "stop",
            "amplitude": 0.02,
            "duration": 6.5
        }
    ],
    "taskResults": [
        {
            "taskName": "Task1_IntroduceYourself",
            "successful": true,
            "speechDuration": 6.5,
            "taskDuration": 38.1,
            "responseType": "Successful"
        },
        {
            "taskName": "Task2_WorkWithTeam",
            "successful": true,
            "speechDuration": 8.2,
            "taskDuration": 120.5,
            "responseType": "Successful"
        },
        {
            "taskName": "Task3_GivePresentation",
            "successful": false,
            "speechDuration": 1.2,
            "taskDuration": 35.0,
            "responseType": "Unsuccessful"
        }
    ]
}
```

### Event Type Numbers (for backend parsing):

| Number | Event Type |
|--------|-----------|
| 0 | TaskStarted |
| 1 | TaskCompleted |
| 2 | NPCReaction |
| 3 | UserSpeechDetected |
| 4 | UserSpeechEnded |
| 5 | UserGazeEvent |
| 6 | SceneTransition |
| 7 | FadeStarted |
| 8 | FadeCompleted |
| 9 | SessionStarted |
| 10 | SessionEnded |
| 11 | SessionPaused |
| 12 | SessionResumed |
| 13 | UserStoodUp |
| 14 | UserSatDown |
| 15 | DialoguePlayed |
| 16 | UIShown |
| 17 | UIHidden |

### Scenario State Numbers:

| Number | State |
|--------|-------|
| 0 | None |
| 1 | Onboarding |
| 2 | Task1_Intro |
| 3 | Task1_Response |
| 4 | Task2_Transition |
| 5 | Task2_GroupWork |
| 6 | Task2_Response |
| 7 | Task3_Presentation |
| 8 | Task3_Response |
| 9 | SessionEnd |

### Database Table Suggestion:

```sql
-- Main sessions table
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    duration_seconds FLOAT
);

-- Events timeline
CREATE TABLE scenario_events (
    id SERIAL PRIMARY KEY,
    session_id TEXT REFERENCES sessions(id),
    timestamp FLOAT,
    event_type INTEGER,
    scenario_state INTEGER,
    details TEXT
);

-- Eye tracking
CREATE TABLE gaze_data (
    id SERIAL PRIMARY KEY,
    session_id TEXT REFERENCES sessions(id),
    timestamp FLOAT,
    gaze_origin_x FLOAT, gaze_origin_y FLOAT, gaze_origin_z FLOAT,
    gaze_direction_x FLOAT, gaze_direction_y FLOAT, gaze_direction_z FLOAT,
    hit_target TEXT,
    fixation_duration FLOAT
);

-- Heart rate
CREATE TABLE heart_rate_data (
    id SERIAL PRIMARY KEY,
    session_id TEXT REFERENCES sessions(id),
    timestamp FLOAT,
    heart_rate INTEGER,
    confidence FLOAT
);

-- Speech
CREATE TABLE speech_data (
    id SERIAL PRIMARY KEY,
    session_id TEXT REFERENCES sessions(id),
    timestamp FLOAT,
    event_type TEXT,
    amplitude FLOAT,
    duration FLOAT
);

-- Task results
CREATE TABLE task_results (
    id SERIAL PRIMARY KEY,
    session_id TEXT REFERENCES sessions(id),
    task_name TEXT,
    successful BOOLEAN,
    speech_duration FLOAT,
    task_duration FLOAT,
    response_type TEXT
);
```

---

## 5. When Is Real Headset Testing Required?

| What | When | Why |
|------|------|-----|
| Basic flow testing | Can do NOW in Editor with XR Device Simulator | Verify tasks run, NPCs react, data exports |
| Real eye tracking data | Only on Quest Pro headset | Simulator cannot generate real gaze data |
| Real heart rate data | Only on Quest Pro headset | Requires headset sensor |
| Real speech data | Works in Editor (Mac microphone) | No headset needed |
| Final demo/presentation | Quest Pro headset | To show the full VR experience |

**Minimum headset testing needed:** 1-2 hours on Day 1 or Day 2 to collect 3-5 real session files.

---

## 6. Risks & What to Avoid

### Biggest Time-Wasting Mistakes:

| Mistake | Why It Wastes Time | What to Do Instead |
|---------|-------------------|-------------------|
| Waiting for real data before starting backend | Blocks 2 days of parallel work | Use mock JSON immediately |
| Trying to make the VR experience perfect | You can spend forever tweaking animations and timing | Good enough is good enough — focus on the full pipeline working |
| Building a complex database architecture | Over-engineering for a graduation demo | Use simple flat tables matching the JSON structure |
| Debugging XR Device Simulator issues | Simulator is clunky and unreliable on macOS | Test on real Quest Pro instead — it's faster |
| Adding new features | Tempting but dangerous this close to deadline | Feature freeze — only fix bugs |
| Each person working in isolation | Integration fails on the last day | Share the mock JSON TODAY, test integration on Day 2 |

### What to Absolutely Avoid:

1. **DO NOT** add new scripts, features, or NPC behaviors
2. **DO NOT** refactor existing code
3. **DO NOT** switch to a different database or framework
4. **DO NOT** spend more than 1 hour on any single bug — mark it as known issue and move on
5. **DO NOT** wait for one team member to finish before others start

### Priority Order (If Running Out of Time):

| Priority | What | Why |
|----------|------|-----|
| 1 | Unity exports JSON correctly | Without data, nothing downstream works |
| 2 | Database imports JSON | Proves the pipeline works |
| 3 | Dashboard shows session summary + task results | Minimum viable demo |
| 4 | Dashboard shows heart rate chart | Visual impact for presentation |
| 5 | Dashboard shows gaze patterns | Nice to have |
| 6 | Data validation/filtering | Can be mentioned as "implemented" even if basic |

---

## Quick Action Items — Do These RIGHT NOW

| # | Action | Who | Time |
|---|--------|-----|------|
| 1 | Run one VR session in Editor, export the JSON file | You | 10 min |
| 2 | Share the JSON file with all team members via chat/email | You | 2 min |
| 3 | Backend person: create database tables using the SQL above | Backend | 30 min |
| 4 | Dashboard person: start building with the mock JSON | Dashboard | Start now |
| 5 | You: test on Quest Pro headset, collect 3-5 real sessions | You | 1-2 hours |
| 6 | Everyone: integration test on Day 2 | Everyone | 2 hours |
