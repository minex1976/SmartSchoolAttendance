# Student privacy and biometric safeguards

This project may eventually process biometric information about students, including minors.

Before enrolling any student's face:
- Obtain the necessary school authorization and parent/guardian consent where required.
- Explain the purpose, retention period, access rules and alternative attendance method.
- Provide a non-biometric option (manual teacher verification or school ID/QR).
- Avoid retaining raw face photos unless genuinely necessary.
- Protect biometric templates with encryption and access controls.
- Do not use a failed match as automatic proof of absence or misconduct.
- Keep an audit trail for manual corrections.
- Define deletion and retention procedures.

## Recognition status
The included ML Kit analyzer only detects the number of faces in a frame. It does not identify a student, prove liveness, or prevent presentation attacks. Do not use it as an identity verification system.


## Face recognition pilot safeguards

The current recognition pilot stores only encrypted numerical embeddings. It uses AES-256-GCM with an Android Keystore key. Templates are excluded from JSON backup/restore and Android automatic backup is disabled. Face data can be deleted per student from the Students screen. A face match is only a suggestion: teacher confirmation is required. There is not yet a robust liveness / presentation-attack detector, so do not use this feature without direct supervision and a manual alternative. See `FACE_RECOGNITION.md` and `FACE_MODEL_NOTICE.md`.
