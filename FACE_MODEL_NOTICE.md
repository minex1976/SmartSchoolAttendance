# Face model notice

This project uses Intel's `face-reidentification-retail-0095` face-embedding model converted to TensorFlow Lite as `intel0095_float32.tflite`.

- Model source: OpenVINO Open Model Zoo, model files from release 2023.0; the TensorFlow Lite conversion and model manifest are published in the `hugocornellier/face_detection_tflite` repository, tag `models-v2`.
- Model input: 128x128 RGB float values in [-1, 1].
- Model output: 256-dimensional face embedding.
- Model SHA-256: `0dd1addf3b165e61b1f1a1a957eeeaf1b9ce0c33472d48faa52b92a4fc9a83a0`.
- The model weights and referenced conversion code are identified as Apache-2.0 in the upstream model notice. Include the upstream Apache-2.0 notice when redistributing the model.

Important provenance caveat: Intel does not identify the training dataset in the model card. Upstream analysis notes that it may be VGGFace2 based on the classifier class count, but that is an inference, not a confirmed fact. Review the original model card, Open Model Zoo license and dataset provenance before broader or commercial deployment.

The app does not download the model at runtime. GitHub Actions downloads the pinned model artifact at build time and verifies its SHA-256 before building the APK.
