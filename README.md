# CampusFit · Android workshop

Build a fitness diary for the time between classes. Your first milestone is to log a walk and see the progress ring change.

## Start here

1. Open [Google AI Studio](https://aistudio.google.com/) and choose Build → Android.
2. Open [CampusFit.txt](CampusFit.txt) on GitHub. Copy the entire prompt using the copy button or Raw view and paste it into AI Studio.
3. Run the generated app in the preview. Use fictional entries for the workshop.
4. Work through the checks below, then try one [extension](Challenges.md).
5. Once your Android project is on GitHub, copy [the CI/CD prompt](CI-CD.txt) into the same AI Studio chat. Review the generated Gradle and workflow files before pushing them to your own app repository.
6. If SDK setup fails with `Failed to find package 'tools'`, paste [the Android SDK fix prompt](06-Android-SDK-Fix.txt) into the same AI Studio chat. Review and push the workflow change, then check the new run in GitHub Actions.

This repository contains prompts and exercises. Each student generates their own Android project. AI Studio needs internet during development. The finished tracker should run offline.

## Copy this prompt into AI Studio

No ZIP download needed. Use the copy button in the upper right corner of the block below.

```text
Build CampusFit, a native Android app in Kotlin and Jetpack Compose with Material 3. Implement the working app in the current project and compile it. Keep it beginner-friendly and offline. Use manual entries only. No account, network, API keys, sensors or permissions.

Design for a student checking progress between lectures. Use an off-white background, deep green text, lime accents and large readable numbers. Avoid gradients and clutter. Use accessible labels, 48dp touch targets and scrolling on small screens.

Today tab
Show today's date, active minutes and a progress ring against an editable daily goal (initial demo value 30 minutes). Always show the actual total even above the goal. Cap the ring at 100%. Show water in mL with a +250 mL button and Undo for the last drink today.
Add a prominent Log activity button opening a sheet with walking, cycling, badminton, gym or other, and whole minutes from 1 to 1440. Reject invalid input inline. Save once, close the sheet and update totals immediately. Show today's entries with delete and undo.

Week tab
Display the last seven local calendar days including today, with labelled bars for active minutes, zero for missing days and a weekly total. Tapping a day shows its entries and water total. Handle an empty week gracefully.

Store dated entries and the positive whole-minute goal locally using SharedPreferences and JSON. Derive totals from entries. Refresh dates at midnight and on resume. Preserve data across rotation and relaunch. Start empty. Add a confirmed clear-all option.

Build and fix errors. Check that 12 minutes walking plus 18 badminton reaches 30, deleting the walk leaves 18, and two water taps then Undo leaves 250 mL. Report what you actually tested and any remaining limitations.
```

## Test with a partner

| Action | Expected result |
|---|---|
| Start with empty data | Zero totals and seven labelled days |
| Try blank, 0, -5 and 2.5 minutes | No entry saved |
| Add 12 minutes walking and 18 badminton | 30 minutes today and this week |
| Set goal to 20 | Full ring with 30 still displayed |
| Delete the walk | 18 minutes and 90% |
| Add water twice and undo once | 250 mL |
| Close and reopen the app | 18 minutes, 250 mL and goal of 20 |
| Cancel clear-all | All entries remain |

## If something breaks

Copy the first error into AI Studio with this request.

> Reproduce the issue using the steps below. Make the smallest fix that preserves the existing screens and data. Rebuild and explain the fix in two sentences. Here are my steps, expected result and actual error.

## Suggested 60-minute session

Allow 10 minutes for setup, 20 for generation and debugging, 10 for partner testing, 15 for extensions and 5 for demos. With 60 students, form 12 groups of five for the extension round. Each student keeps their own app.
