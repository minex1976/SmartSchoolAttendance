# Milestone 2: Attendance Register

## Implemented in source
- Start a register for a selected class, section and subject.
- Populate it with active students from that exact class and section.
- Mark each student Present, Absent, Late or Excused.
- Change marks until the session is finalized.
- Prevent finalization while any student remains NEEDS_REVIEW.
- Show status totals and the number still needing review.
- Browse recent sessions and reopen them for review. Finalized sessions are read-only.
- Keep the existing Room schema version and remove destructive migration fallback.

## Not yet implemented
- Automated face identity recognition, QR verification, teacher login, Firebase sync, exportable reports, and production device testing.

## Verification note
The source archive and key project files are checked for completeness and ZIP integrity. This environment has no Android SDK or Gradle installation, so an Android APK build and on-device test could not be run here.
