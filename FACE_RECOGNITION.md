# Face recognition implementation status

## Included in this source update

- Offline face detection using ML Kit.
- Face crop, eye-line rotation correction and 128x128 RGB preprocessing.
- Intel `face-reidentification-retail-0095` TensorFlow Lite embedding model (256-dimensional output).
- Three-sample minimum enrollment per student; up to five samples are stored.
- L2-normalized embeddings and cosine-similarity open-set matching.
- Conservative provisional similarity and runner-up margin gates.
- Human confirmation dialog before any face suggestion changes attendance.
- AES-256-GCM encryption of templates using a non-exportable Android Keystore key.
- Face template database migration from Room version 1 to version 2.
- Face templates are deliberately excluded from portable JSON backups. Restored students must be enrolled again on that device.
- Android automatic backup is disabled so biometric database material is not silently copied by device backup.
- GitHub Actions downloads the model at build time and verifies its SHA-256 before compiling.

## How to use it

1. Open Students.
2. Register the student as usual.
3. Tap **Enroll face** and capture a clear, front-facing sample.
4. Repeat until the app reports that three samples have been enrolled. Use slightly different natural angles, not extreme poses.
5. Repeat for the students in the class. Students without face enrollment remain eligible for manual attendance.
6. Start a classroom attendance register.
7. Tap **Scan face to mark Present** and capture one student at a time, close enough for a clear face image.
8. If the app suggests a match, visually verify the student and tap **Confirm Present**. Reject an incorrect suggestion and use manual marking.

## Important limitations: not yet production-certified

- The current capture flow uses Android's one-shot camera preview contract. It is a first usable capture flow, not a continuous live camera scanner. Preview image resolution and camera behaviour vary by device.
- The model's threshold (0.78 cosine similarity, with a 0.08 runner-up margin) is provisional. It has not been calibrated against this school's students, lighting, camera or the Samsung Galaxy A05. Human confirmation is therefore mandatory.
- No reliable presentation-attack / liveness detector is included yet. A photo or video replay may fool a face matcher. Never treat a match alone as proof of liveness; retain teacher supervision and the manual/QR alternative.
- The face crop uses ML Kit face bounds and eye-line rotation. It is not a full 3D landmark alignment pipeline. Recognition quality must be evaluated under the actual classroom conditions.
- The downloaded model is Intel's 256-dimensional face-reidentification model, not a school-specific model. It is not guaranteed to distinguish every student reliably.
- The model binary is fetched by the GitHub Actions workflow rather than stored in this ZIP. The workflow pins the source tag and verifies the published SHA-256.
- This environment does not have the Android SDK or Gradle, so this update has not been compiled or tested on the phone. The first GitHub Actions build is the compile gate.

## Required pilot test before operational use

Use a small volunteer group first, with teacher supervision. For every enrolled student, perform repeated genuine attempts across different times and lighting, and attempts by other enrolled students. Record false matches, missed matches and time to complete. Do not use the feature for consequential attendance decisions until false-match performance is acceptable. Keep manual attendance available throughout the pilot.

## Biometric data handling

- The app stores encrypted numerical templates, not enrollment photos.
- AES-GCM keys are generated and retained in Android Keystore. Templates are device-bound.
- Deleting a student's face data removes that student's stored templates and enrollment marker.
- Portable backup/restore intentionally omits face templates; after restore, re-enroll students on the destination phone.
- Android automatic backup is disabled for the app.
- Do not upload face images or templates to GitHub, issue trackers, or public repositories.
