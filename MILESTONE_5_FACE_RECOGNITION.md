# Milestone 5: Offline face enrollment and matching core

This milestone adds the first integrated biometric recognition workflow to the personal Android app. It is a supervised pilot implementation, not a production-certified liveness system.

### Implemented

- Student face enrollment with three required samples and a five-sample maximum.
- Offline ML Kit face detection and Intel TFLite 256-D embedding generation.
- AES-GCM encrypted, Android-Keystore-protected templates.
- Room v1-to-v2 migration that preserves existing student and attendance records.
- Face match suggestions for students in the active attendance register.
- Human confirmation before writing a FACE_VERIFIED attendance mark.
- Manual attendance fallback and per-student biometric deletion.
- Biometric templates excluded from portable backup and OS auto-backup disabled.
- GitHub Actions model download with SHA-256 verification.

### Not yet implemented / not yet verified

- Continuous CameraX live scanning.
- A validated anti-spoof / liveness model.
- Threshold calibration on the actual Galaxy A05 and enrolled class.
- Device performance, battery and accuracy testing.
- Android APK compilation in this environment.

Do not treat a suggested match as an automatic identity proof. The teacher must visually confirm it until the supervised pilot establishes acceptable false-match behaviour and liveness protection is added.
