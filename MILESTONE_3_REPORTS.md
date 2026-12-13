# Milestone 3: Attendance Reports

This milestone adds an on-device Reports tab to the personal attendance app.

## Included
- Daily, weekly (Monday-Sunday), and monthly summaries for the current calendar period.
- Present, late, absent, and excused totals.
- Attendance rate calculated as (Present + Late) / (Present + Late + Absent); excused records are excluded.
- Frequent-absence list across all finalized attendance sessions, showing up to 20 students.
- Reports include finalized sessions only; unfinished registers are excluded.
- Attendance records are read from Room without deleting or rewriting student/session data.

## Data and compatibility
- No Room entity or schema version changes are made.
- Existing student, attendance, and session tables are retained.
- The report queries read the complete attendance and session history rather than a limited recent-record window.

## Validation status
- Source-level review and ZIP integrity checks are performed when packaging.
- An Android build and on-device test still require an Android SDK/Gradle build environment and must be completed before treating this as a production APK.
