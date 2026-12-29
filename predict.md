Predict completed.

Model output (not a diagnosis)
lung_n
Model score (not calibrated)
41.45%
Task folder: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_142356_predict_57f9867c

WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798554239.786130    8675 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798554240.241691    8675 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798554260.252634    8675 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 14:24:32,206 - __main__ - INFO - Starting predictions...
E0000 00:00:1798554272.278542    8675 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.

============================================================
PREDICTION RESULT
============================================================
Predicted Class: lung_n
Confidence: 41.45%

Probabilities:
  lung_aca            : 0.3792 (37.92%)
  lung_n              : 0.4145 (41.45%)
  lung_scc            : 0.2063 (20.63%)
============================================================

2026-12-29 14:25:04,070 - __main__ - INFO - Predictions completed!
INFO:__main__:Predictions completed!
