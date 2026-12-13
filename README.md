# Smart School Attendance - Personal Edition 1.0

Android source project scaffold for a single-teacher classroom attendance app, designed around a Samsung Galaxy A05 and up to 300 students.

## Current contents
- Kotlin Android application using Jetpack Compose.
- Local Room database for students and attendance sessions.
- Student registration with class and section.
- Classroom attendance register with Present, Absent, Late and Excused statuses.
- Attendance status corrections before finalization.
- Session history with read-only review of finalized registers.
- CameraX + ML Kit face-detection dependency and analyzer scaffold.
- Offline-first data model.
- Firebase configuration guide for later cloud backup/synchronization.

## Important implementation status
This is an evolving **Android source project, not a finished or tested APK**. The current source includes a first supervised face-enrollment and offline matching workflow. It is not yet production-certified: continuous live scanning, robust liveness / anti-spoof detection, threshold calibration and real-device testing remain outstanding. Every face match requires teacher visual confirmation. Manual attendance remains available.

Cloud synchronization is not active until a Firebase project is configured and the sync worker is implemented. Local records remain on the device. Teacher authentication is not yet integrated into the app UI.

## Attendance Register milestone
1. Register students with a class and section.
2. Open Attendance, enter the class, section and subject, then start the register.
3. Each active student in that class and section is added as `NEEDS_REVIEW`.
4. Mark each student Present, Absent, Late or Excused. You can change a mark any number of times before finalizing.
5. Finalize only when the `Still to review` count is zero.
6. Open History to review saved sessions. Finalized sessions are read-only.

The session and attendance records are written to Room. The database is now schema version 2, with a migration that adds the encrypted face-template table while preserving existing student and attendance records. The destructive migration fallback remains removed.

## Build requirements
- Android Studio or command-line Android SDK
- JDK 17
- Android Gradle Plugin / Gradle versions declared in the project
- Android SDK platform 35

Open the project folder in Android Studio, allow Gradle sync, then build the `app` debug APK.
No APK is included because this build environment does not have the Android SDK or Gradle installed.

## Initial setup
1. Open the project in Android Studio.
2. Let Gradle download dependencies.
3. Run on the Samsung Galaxy A05 with USB debugging enabled.
4. Test student creation and attendance records before using real class data.
5. Follow `FIREBASE_SETUP.md` before enabling cloud backup.
6. Follow `PRIVACY_AND_BIOMETRICS.md`, `FACE_RECOGNITION.md` and `FACE_MODEL_NOTICE.md` before collecting student facial data.
7. For GitHub Actions builds, upload the *contents* of this project folder to the repository root, including the hidden `.github` directory. The workflow downloads the face model and verifies its SHA-256 before building.

## Package
`com.smartattendance.personal`


## Milestone 3: Reports
See `MILESTONE_3_REPORTS.md` for the daily, weekly, monthly, attendance-rate, and frequent-absence report behavior. Reports use finalized sessions only and do not change the Room schema.


## Milestone 4: Export and backup

Open the **Backup** tab to create a complete local JSON backup, restore a compatible backup, or export attendance records to CSV for Excel/Google Sheets. Restore replaces current student and attendance data, so create a current backup first. See `MILESTONE_4_BACKUP_EXPORT.md` for details. This is file-based local backup, not automatic cloud sync.


## Face recognition pilot implementation

See `FACE_RECOGNITION.md` for enrollment, scanning, privacy controls, limitations and the required supervised pilot. See `FACE_MODEL_NOTICE.md` for model provenance and license notes. Face templates are encrypted and device-bound; they are not included in portable backups. The current build uses a supervised one-shot camera capture and human confirmation. Continuous scanning and robust liveness detection remain future work.
