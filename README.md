# MicroWakeWord-C

This library is based/inspired on ESPHome's `micro_wake_word` C++ implementation, but with changes such as:

- Removal of RTOS related stuff
- C API
- Removed some dynamic memory allocation

Another difference is that it (currently) supports only one model at a time, and does not support VAD models.

# Requirements

- TensorFlow Lite Micro
- MicroSpeechFeatures