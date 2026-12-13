# Milestone 4: Data Export and Local Backup

This milestone adds local file export and restore using Android's document picker. No student data is uploaded to a cloud service.

## Features

- Full JSON backup of students, attendance sessions and attendance records.
- Restore from a compatible Smart School Attendance JSON backup.
- Restore validates the backup format/version and checks that attendance rows refer to students and sessions in the same backup.
- Restore is performed in a Room transaction. If an insert fails, the transaction rolls back instead of leaving a partially restored database.
- A confirmation dialog warns that restore replaces current student and attendance data.
- CSV export of attendance records with student ID/name, class/section, subject, session date/state, attendance status, timestamp and marking method. CSV can be opened in Excel or Google Sheets.

## How to use

1. Open the **Backup** tab.
2. Choose **Create full backup** and save the JSON file in a secure location.
3. Choose **Export attendance CSV** to create a spreadsheet-friendly report.
4. To recover data, choose **Restore from backup**, confirm the replacement warning, and select a backup JSON file.

## Important safeguards and limitations

- Restore replaces the current students, sessions and attendance records. Always create a fresh backup first.
- Only backups with the supported format identifier and version are accepted.
- Keep backup files private. They contain student names, student codes and attendance history.
- This is local file backup, not automatic cloud synchronization. Keep a copy outside the phone (for example, in a secure computer or private cloud folder).
- The app does not currently store actual face templates. This backup covers the Room student/session/attendance tables only.
- APK compilation and on-device testing are still required. The build environment used to prepare this source package does not include the Android SDK/Gradle wrapper.

## Package version

Android `versionCode` is set to 4 and `versionName` to `1.0.4-personal` so this source represents the fourth incremental project milestone.
