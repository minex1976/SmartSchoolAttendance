# Firebase cloud backup - setup guide

Cloud synchronization is intentionally not enabled in this starter project.

To add it safely:
1. Create a Firebase project owned by you.
2. Register the Android package `com.smartattendance.personal`.
3. Download `google-services.json` into `app/` (do not share it publicly).
4. Enable Firebase Authentication and Firestore.
5. Configure strict Firestore security rules so only your authenticated account can read/write your records.
6. Implement a WorkManager-based outbox sync with stable record IDs and conflict handling.
7. Test airplane-mode capture, reconnection, duplicate prevention and restore.

Do not put Firebase Admin/service-account credentials in the Android app. Never publish private keys in the source ZIP.
