Prediction result
PREDICTED TISSUE TYPE

Lung adenocarcinoma
Cancer-associated tissue class

Top class model score
68.85%
The highest score determines the predicted class. Scores are not calibrated probabilities and do not measure the chance that a person has cancer.

This result classifies the image only; it cannot confirm or rule out cancer in a person. A model trained on the small demo dataset is for testing only.

Scores for each tissue class
Lung adenocarcinoma: 68.85%

Normal / benign lung tissue: 28.05%

Lung squamous cell carcinoma: 3.11%

Technical class code: lung_aca

Technical details and task log

Task folder: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_172339_predict_bae0fa1b

WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798565022.437247   16295 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798565022.926955   16295 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798565037.141208   16295 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 17:24:10,566 - __main__ - INFO - Starting predictions...
E0000 00:00:1798565050.639832   16295 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.

============================================================
PREDICTION RESULT
============================================================
Predicted Class: lung_aca
Confidence: 68.85%

Probabilities:
  lung_aca            : 0.6885 (68.85%)
  lung_n              : 0.2805 (28.05%)
  lung_scc            : 0.0311 (3.11%)
============================================================

2026-12-29 17:24:35,153 - __main__ - INFO - Predictions completed!
INFO:__main__:Predictions completed!
