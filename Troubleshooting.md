🔧 TROUBLESHOOTING

This page covers common problems you may encounter while installing or using Monoposto Championship Manager.

If something goes wrong, start with the section that matches your problem.

━━━━━━━━━━━━━━━━━━━━

📥 APK WILL NOT DOWNLOAD

If the APK does not download:

• Check your internet connection
• Refresh the GitHub page
• Try downloading again
• Make sure you have enough free storage
• Try using Chrome or another browser
• Check that your browser has permission to download files

If you are downloading from GitHub, make sure you are selecting the actual APK file and not the source-code ZIP.

━━━━━━━━━━━━━━━━━━━━

📦 I DOWNLOADED A ZIP INSTEAD OF AN APK

A ZIP file cannot be installed as an Android app.

You need the actual APK file.

Look for a file such as:

app-debug.apk

or a release APK.

If GitHub Actions created the APK as an artifact, GitHub may first download a ZIP containing the APK.

In that case:

1. Open Files or My Files.
2. Open Downloads.
3. Tap the downloaded ZIP.
4. Extract it.
5. Open the extracted folder.
6. Tap app-debug.apk.
7. Install it.

━━━━━━━━━━━━━━━━━━━━

📲 APK WILL NOT INSTALL

If Android refuses to install the APK:

1. Open the APK again.
2. If Android blocks installation, tap Settings.
3. Enable Allow from this source.
4. Return to the installer.
5. Tap Install.

Also check that:

• The APK finished downloading completely
• You have enough storage space
• You are not trying to install the ZIP file
• The APK is compatible with your Android device

━━━━━━━━━━━━━━━━━━━━

⚠️ “INSTALL UNKNOWN APPS” WARNING

This warning appears because the app is being installed outside the Google Play Store.

To continue:

Settings

↓

Allow from this source

↓

Return

↓

Install

Only install APKs from sources you trust.

━━━━━━━━━━━━━━━━━━━━

❌ “APP NOT INSTALLED”

If Android says:

APP NOT INSTALLED

possible causes include:

• Not enough storage space
• APK corruption
• A conflicting older installation
• Different signing key from an already installed version
• Incompatible Android version

Try:

1. Restarting the device.
2. Downloading the APK again.
3. Making sure you have enough storage.
4. Backing up your championship data.
5. Uninstalling the older version only if necessary.
6. Installing the new APK again.

⚠️ Uninstalling may remove locally stored championship data, so export a backup first if possible.

━━━━━━━━━━━━━━━━━━━━

🔑 UPDATE WILL NOT INSTALL OVER OLD VERSION

Android only allows an APK to update an existing app if certain application and signing details match.

If a newly built APK was signed differently, Android may reject the update.

Possible solution:

1. Export your championships.
2. Uninstall the existing app.
3. Install the new APK.
4. Import your championships again.

Only do this after creating a backup.

━━━━━━━━━━━━━━━━━━━━

🚪 APP OPENS AND IMMEDIATELY CLOSES

If the app crashes as soon as it opens:

• Restart your device
• Try opening the app again
• Make sure you installed the newest APK
• Check whether the APK downloaded correctly
• Check your Android version
• Report the issue on GitHub if it continues

When reporting the problem, include:

• Device model
• Android version
• App version
• What happened before the crash

━━━━━━━━━━━━━━━━━━━━

⬛ APP SHOWS A BLANK OR BLACK SCREEN

If the app opens but does not display correctly:

1. Close the app completely.
2. Open it again.
3. Restart the device.
4. Make sure you are using the latest version.
5. Report the problem if it continues.

A screenshot is especially useful when reporting visual problems.

━━━━━━━━━━━━━━━━━━━━

🏆 I CANNOT CREATE A CHAMPIONSHIP

Check that all required championship information has been entered.

This may include:

• Championship name
• Season/year
• Number of races

Avoid invalid values such as:

• Empty names
• Negative race counts
• Invalid numeric values

If the Create button still does not work, restart the app and try again.

━━━━━━━━━━━━━━━━━━━━

🏎️ A DRIVER IS MISSING

Each championship should contain:

24 drivers

If a driver appears to be missing:

• Check Drivers & Teams
• Check whether the driver was renamed
• Check their team assignment
• Make sure the correct championship is open

Each team should contain exactly two drivers.

━━━━━━━━━━━━━━━━━━━━

👥 A TEAM HAS THE WRONG NUMBER OF DRIVERS

The championship structure requires:

12 teams

2 drivers per team

If a team assignment looks wrong, open driver/team management and correct the assignments.

Avoid leaving:

• Teams with one driver
• Teams with three drivers
• Drivers without a team

━━━━━━━━━━━━━━━━━━━━

🔢 DRIVER NUMBER IS REJECTED

If a driver number cannot be saved:

• Make sure it is a valid number
• Remove letters or symbols if they are not allowed
• Check whether another driver already uses the same number
• Make sure the field is not empty

━━━━━━━━━━━━━━━━━━━━

🗓️ A RACE IS MISSING

If a race does not appear:

• Make sure the correct championship is open
• Check the race-management section
• Confirm that the race was actually saved
• Check whether it was accidentally deleted
• Check the race order

━━━━━━━━━━━━━━━━━━━━

↕️ RACE ORDER IS WRONG

If rounds are out of order, use the race-management controls to reorder them.

After reordering, check the round numbers again.

Example:

Round 4 — Japan

Round 5 — Monaco

can be changed to:

Round 4 — Monaco

Round 5 — Japan

━━━━━━━━━━━━━━━━━━━━

🏁 I CANNOT SAVE A RACE RESULT

Before saving, make sure:

• All required drivers are included
• No finishing position is duplicated
• DNF and DNS entries are valid
• The race itself is valid
• The fastest-lap driver is selected correctly if required

The app may block invalid race data to protect championship calculations.

━━━━━━━━━━━━━━━━━━━━

🚫 DUPLICATE FINISHING POSITION ERROR

Two drivers cannot occupy the same finishing position.

Invalid:

P1 — Driver A

P1 — Driver B

Correct:

P1 — Driver A

P2 — Driver B

Check the entire result before saving.

━━━━━━━━━━━━━━━━━━━━

❌ DNF LOOKS WRONG

DNF means:

DID NOT FINISH

Use DNF only if the driver started the race but failed to finish.

If the driver did not start at all, use:

DNS

━━━━━━━━━━━━━━━━━━━━

🚫 DNS LOOKS WRONG

DNS means:

DID NOT START

A DNS should not be entered as a normal finishing position.

Correct the race result if the driver was marked incorrectly.

━━━━━━━━━━━━━━━━━━━━

⚡ FASTEST LAP IS WRONG

If the wrong driver was selected for fastest lap:

1. Open the completed race.
2. Edit the result.
3. Change the fastest-lap driver.
4. Save again.

The fastest-lap statistic and bonus points should then be recalculated.

━━━━━━━━━━━━━━━━━━━━

📊 STANDINGS LOOK WRONG

If the standings do not look correct, check:

• Race results
• Fastest laps
• Scoring settings
• DNF/DNS entries
• Whether all completed races were saved

The championship is calculated from the underlying race data.

A single incorrect race result can affect multiple standings positions.

━━━━━━━━━━━━━━━━━━━━

🧮 POINT TOTAL LOOKS WRONG

Check the scoring system first.

Default:

P1 — 25

P2 — 18

P3 — 15

P4 — 12

P5 — 10

P6 — 8

P7 — 6

P8 — 4

P9 — 2

P10 — 1

P11–P24 — 0

Fastest Lap — 1

If you changed the scoring system, the app will use those custom values instead.

━━━━━━━━━━━━━━━━━━━━

⚖️ TWO DRIVERS HAVE THE SAME POINTS

This is not automatically an error.

The app uses tiebreakers.

The order is based on:

1. Most wins
2. Most second-place finishes
3. Most third-place finishes
4. Continue through finishing positions
5. Final deterministic fallback if necessary

See:

📊 [[Points and Standings]]

━━━━━━━━━━━━━━━━━━━━

🏭 CONSTRUCTOR POINTS LOOK WRONG

Constructor points are based on both drivers.

Check:

• Driver 1's race points
• Driver 2's race points
• Fastest-lap bonus
• Driver team assignments

Example:

Driver A — 18 PTS

Driver B — 10 PTS

Team total:

28 PTS

━━━━━━━━━━━━━━━━━━━━

🔄 STANDINGS CHANGED AFTER EDITING AN OLD RACE

This is expected.

Changing an old result can affect:

• Driver points
• Constructor points
• Wins
• Podiums
• Fastest laps
• Statistics
• Tiebreakers
• Championship positions

The app recalculates the championship from the stored results.

━━━━━━━━━━━━━━━━━━━━

📈 STATISTICS LOOK WRONG

Statistics are created from race data.

If a statistic seems incorrect, check the original race results.

For example:

Wrong win count

↓

Check P1 results

Wrong DNF count

↓

Check DNF entries

Wrong fastest-lap count

↓

Check fastest-lap selections

━━━━━━━━━━━━━━━━━━━━

💾 EXPORT DOES NOT WORK

If championship export fails:

• Try again
• Check storage availability
• Make sure the championship is valid
• Choose a different save location
• Confirm the app has any required file-access permission

If possible, save to:

Downloads

or

Documents

━━━━━━━━━━━━━━━━━━━━

📥 IMPORT DOES NOT WORK

If a championship cannot be imported, the backup may be:

• Corrupted
• Incomplete
• From an incompatible version
• Manually modified
• Not a valid Monoposto Championship Manager backup

Try importing the original exported file again.

━━━━━━━━━━━━━━━━━━━━

📄 BACKUP FILE WAS EDITED MANUALLY

Manually changing a backup can make it invalid.

If import fails after editing the file, use an untouched copy of the original backup.

━━━━━━━━━━━━━━━━━━━━

🗑️ I ACCIDENTALLY DELETED A CHAMPIONSHIP

If the championship was deleted and no backup exists, recovery may not be possible.

This is why regular exports are recommended.

If you have a backup:

1. Open the app.
2. Choose Import Championship.
3. Select the backup.
4. Restore it.

See:

💾 [[Backup and Restore]]

━━━━━━━━━━━━━━━━━━━━

📱 I CHANGED DEVICES

To move your championship:

1. Export it on the old device.
2. Transfer the backup file.
3. Install the app on the new device.
4. Import the backup.

━━━━━━━━━━━━━━━━━━━━

🔄 APP UPDATE CAUSED A PROBLEM

If a new version behaves incorrectly:

• Restart the app
• Restart the device
• Check whether a newer fix exists
• Report the issue on GitHub

Do not immediately uninstall the app if you have important championship data.

Export a backup first if possible.

━━━━━━━━━━━━━━━━━━━━

🌐 APP DOES NOT WORK WITHOUT INTERNET

The core championship manager is intended to work offline.

Internet may be required for:

• Downloading the APK
• Downloading updates
• Accessing GitHub
• Reporting bugs

Race management itself should not require an internet connection.

━━━━━━━━━━━━━━━━━━━━

📵 GITHUB DOWNLOAD IS NOT WORKING

If GitHub does not download the APK:

• Refresh the page
• Try Chrome
• Disable desktop mode if the page is difficult to use
• Check your connection
• Try the Releases page
• Try downloading the workflow artifact again

━━━━━━━━━━━━━━━━━━━━

⚙️ GITHUB ACTIONS BUILD FAILED

If you are building the APK through GitHub Actions and the workflow turns red:

1. Open Actions.
2. Open the failed workflow.
3. Open the failed build job.
4. Find the step marked with a red X.
5. Read the error message.

When asking for help, send a screenshot of the first actual error inside the failed step.

Do not only send the final:

BUILD FAILED

message, because the useful error is usually above it.

━━━━━━━━━━━━━━━━━━━━

🟡 GITHUB ACTIONS IS STUCK ON YELLOW

Yellow means the workflow is:

• Queued
• Starting
• Or currently running

Android builds can take several minutes, especially the first time.

Open the workflow run to see which step is currently running.

━━━━━━━━━━━━━━━━━━━━

✅ GITHUB ACTIONS FINISHED BUT I CANNOT FIND THE APK

Open the completed workflow.

Scroll to:

Artifacts

Look for something similar to:

Monoposto-Championship-Manager-APK

Download the artifact.

GitHub may download it as a ZIP.

Extract the ZIP to find:

app-debug.apk

━━━━━━━━━━━━━━━━━━━━

📦 SOURCE ZIP CANNOT BE INSTALLED

The Android Studio source project is not an installable app.

Files such as:

build.gradle.kts

settings.gradle.kts

gradlew

app/

are source/build files.

They must first be compiled into an APK.

Do not use a generic ZIP-to-APK converter.

━━━━━━━━━━━━━━━━━━━━

🐛 REPORTING A BUG

If you discover a real app problem, open an Issue in the GitHub repository.

Include:

• Short description
• What you were doing
• What you expected
• What actually happened
• App version
• Android version
• Device model
• Screenshot if useful

━━━━━━━━━━━━━━━━━━━━

✅ GOOD BUG REPORT EXAMPLE

Title:

Standings not updating after editing race

Description:

I edited Round 4 and changed Driver A from P3 to P1.

Expected:

Driver A should receive the new P1 points and win.

Actual:

The race page changed, but the standings stayed the same.

Device:

Samsung Galaxy Tab A9+

Android Version:

16

App Version:

v1.0

This type of report makes bugs much easier to investigate.

━━━━━━━━━━━━━━━━━━━━

❌ BAD BUG REPORT EXAMPLE

“App broken pls fix”

This does not explain:

• What happened
• Where it happened
• How to reproduce it

More information makes fixing the problem much easier.

━━━━━━━━━━━━━━━━━━━━

💡 BEFORE REPORTING A BUG

Try:

1. Check that you are using the latest version.
2. Close and reopen the app.
3. Restart your device.
4. Check whether your input data is valid.
5. Try reproducing the problem.
6. Take a screenshot if possible.

If the problem remains, report it.

━━━━━━━━━━━━━━━━━━━━

📚 RELATED PAGES

For installation help:

🚀 [[Getting Started]]

For race-result problems:

🏁 [[Race Results]]

For points and ranking questions:

📊 [[Points and Standings]]

For backup problems:

💾 [[Backup and Restore]]

For common questions:

❓ [[FAQ]]

━━━━━━━━━━━━━━━━━━━━

🔧 Something not working?

Check the data.

Check the settings.

Try again.

And if it is genuinely broken, report it so it can be fixed.