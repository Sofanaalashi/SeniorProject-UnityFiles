# Phase 2 — Manual Steps (Unity Editor)

## Step 1: Create the GameManager object

All core managers go on a single GameObject for simplicity.

1. In the **Hierarchy**, right-click > **Create Empty**
2. Name it `GameManager`
3. Add the following components (Add Component > search each name):
   - `Scenario Manager`
   - `Session Manager`
   - `Event Logger`
   - `Data Exporter`

## Step 2: Configure Session Manager

1. Select `GameManager` in Hierarchy
2. In the Inspector, find the **Session Manager** component
3. Set:
   - **Max Session Duration:** `900` (15 minutes in seconds)
   - **Warning Duration:** `840` (14 minutes — warns 1 min before max)

## Step 3: Configure Data Exporter

1. On the same `GameManager`, find **Data Exporter**
2. Set:
   - **Pretty Print:** checked (makes JSON readable for debugging; uncheck for smaller files in production)

## Step 4: Verify Script Execution Order (Optional)

To ensure managers initialize in the right order:

1. Go to **Edit > Project Settings > Script Execution Order**
2. Click `+` and add these scripts in this order (lower number = runs first):
   - `ScenarioManager` → `-100`
   - `SessionManager` → `-90`
   - `EventLogger` → `-80`
   - `DataExporter` → `-70`
3. Click **Apply**

This ensures ScenarioManager.Instance is ready before EventLogger tries to subscribe.

## Step 5: Verify in Play Mode

1. Click **Play**
2. Check the Console — you should see no errors from the new scripts
3. The managers are now ready but idle (waiting for the scenario to be started by the Onboarding system in Phase 4)

## Where does session data get saved?

On Quest Pro (Android): `/storage/emulated/0/Android/data/com.YourCompany.YourApp/files/sessions/`
In Editor (Mac): `~/Library/Application Support/YourCompany/YourProject/sessions/`

You can find the exact path by checking the Console log when a session ends — it prints the full file path.
