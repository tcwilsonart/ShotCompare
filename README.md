# Shot Compare - A/B test system performance between multiple Sequences
Record a CSVProfile that starts and stops with your Level Sequence. Allowing you to compare multiple Level Sequences or make edits between recordings. Then drop as many CSV's as you like into the included HTML to visualize the data.

While a much more complicated solution could be dreamt up using Unreal Insights, **Shot Compare** is meant to be a quick and dirty artist friendly phase1 investigation tool.

📺 Walkthrough: https://youtu.be/ANPw-7WNDrA

---

## Contents
This project contains 
- Editor Utility Widget (auto-runs on start)
- Blueprint (runner)
- TestA, TestB Sequences, and Example Level
- CSV Performance Compare Tool (self contained HTML file)

<img src="Images/ShotCompare.png" alt="Shot Compare Editor Utility Widget" width="500px">

<a href="Images/CSVPerformanceCompare.png"><img src="Images/CSVPerformanceCompare.png" alt="CSV Performance Compare Site" width="500px"></a>

---

## Compatibility
Currently only tested in UE 5.7 on Windows and Chromium.

---

## Usage
### Record Sequence CSV's
1. *L_Basic* is the Default Level on open.
2. The EUW will autoplay, otherwise r-click on it and select **Run Editor Utility Widget**.
3. Add the desired **Test Sequence**, you can use the example *LS_TestA*.
4. Assign a **Test Label** which will be the filename suffix, default is *TestA*.
5. If your sequence is long you might limit the recording period using the **Max Time** field.
6. Click **Play & Record CSV** to begin the playback & recording.
7. If you see something is wrong or otherwise need to cancel you can simply stop PIE or use the **Interrupt / Manual Stop** button. This will also Stop the CSVProfile at the current point and write the CSV.
8. Repeat steps 3 - 6 with another sequence to compare against, you can use the example *LS_TestB*. Alternatively, use the same sequence but make any necessary changes that you want to test against, eg. Delete a character.

### Compare CSV's
1. Click the EUW button to **Open External Comparison Tool** or navigate to the Tools HTML and open in your browser.
2. Drag and drop as many CSV's as you would like to compare. Add more later if needed.
3. Use the Baseline radio button to choose your base.
4. Navigate the different graphs and chart. Hover over the `Δ%` change vs base column for the tooltip to help gain understanding.

---

## Add To Your Project
### Method A
You can simply move the files across using Explorer.

Copy `../Content/ShotCompare` over to your project.
Copy `../Tools/ShotCompare` over to your project.

Keep the same folder names and locations to avoid breaking internal links.

### Method B
Use the standard Unreal Migrate function. R-click the EUW and BP > Asset Actions > Migrate

Copy `../Tools/ShotCompare` over to your project using Explorer.

### Gotchas
If you need to relocate the files for your project structure, be sure to move them inside Unreal (not Explorer). Then Update Redirector References. Restart your project.

The HTML launcher will look in that exact location at `../Tools/ShotCompare`. If you decide to put it elsewhere or rename it just mind that the EUW quick launch link will break.

After moving or renaming the EUW, you will need to restart your project. Unreal will probably warn you about it too, something about ini's.

---

## How it works
The Editor Utility Widget
- Feeds your input data to the Blueprint and adds it to the level on Click
- Starts Play In Editor (PIE)
- Removes the Blueprint from the level on completion or end of PIE

The Blueprint
- Adds your Level Sequence to the active Level and starts playback
- Starts and Stops the CSVProfile recording
- Removes the Level Sequence afterwards

CSV's are saved to their default location which is `../Saved/Profiling/CSV`. The EUW provides a quick link for Explorer.

The HTML data viewer is found in this project at `../Tools/ShotCompare/ShotCompare.html`. The EUW also has a quick link for this path.