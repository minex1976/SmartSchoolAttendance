# Face capture and image pipeline changes — 1.1.7

## Changes
- Live camera readiness now requires one centered, suitably sized face, detectable left/right eyes and nose-base landmarks, acceptable sampled luminance, and a minimum sampled Laplacian sharpness score.
- The capture button remains manually operated and requires 20 consecutive stable analysis frames that also pass those quality checks.
- The UI explains common readiness failures (lighting, blur, landmarks, framing).
- Added `FaceImageNormalizer`, which decodes the captured JPEG and applies the EXIF orientation transform, including mirror/transpose flags, exactly once before ML Kit/TFLite processing.
- Bumped Android version to 1.1.7 (versionCode 15).

## Important limitations
- Live brightness and sharpness thresholds are heuristic screening checks. They need calibration against the target devices and classroom lighting; they are not proof of recognition quality.
- The live preview analyzer does not run the full TFLite model on every frame. The captured still image is still passed through `FaceEmbeddingEngine`, which must return a finite, non-zero 256-value embedding before enrollment/matching proceeds.
- EXIF normalization honors metadata; it does not blindly flip all front-camera images. Some camera implementations mirror pixels without recording that operation in EXIF. For those devices, device testing is required before adding a camera-specific pixel flip, because an unconditional flip can make other devices incorrect.
- The reported 256 non-finite output issue is not claimed fixed by these camera changes. The exact model binary is downloaded by GitHub Actions and was not available in the source archive for on-device inference testing here.
- The model-specific five-point alignment contract and matching thresholds still require validation with representative authorized test images. Do not treat this build as validated biometric accuracy until those tests pass.
