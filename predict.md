The selected image is temporarily stored locally while the task runs.

Activity
Predict completed.

Model output (not a diagnosis)
lung_scc
Model score (not calibrated)
49.55%
Task folder: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_152058_predict_dbb3efe8

WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798557662.396830   11704 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798557663.071131   11704 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798557684.333280   11704 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 15:21:45,289 - __main__ - INFO - Starting predictions...
E0000 00:00:1798557705.442584   11704 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.

============================================================
PREDICTION RESULT
============================================================
Predicted Class: lung_scc
Confidence: 49.55%

Probabilities:
  lung_aca            : 0.1445 (14.45%)
  lung_n              : 0.3599 (35.99%)
  lung_scc            : 0.4955 (49.55%)
============================================================

2026-12-29 15:22:21,520 - __main__ - INFO - Predictions completed!
INFO:__main__:Predictions completed!
