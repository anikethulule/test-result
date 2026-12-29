<img width="749" height="497" alt="image" src="https://github.com/user-attachments/assets/e830db6e-bff6-4d24-ba1c-23389174d462" />
<img width="682" height="280" alt="image" src="https://github.com/user-attachments/assets/b1ae495c-a88e-4624-951f-1d448fb1877d" />
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798563000.514465   14136 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798563001.035156   14136 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798563018.807438   14136 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 16:50:31,268 - __main__ - INFO - Starting model evaluation...
E0000 00:00:1798563031.295247   14136 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: === 
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.
2026-12-29 16:50:32,322 - __main__ - INFO - Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/models/best_cnn_model.h5
INFO:__main__:Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/models/best_cnn_model.h5
2026-12-29 16:50:32,324 - src.evaluate - INFO - ModelEvaluator initialized with 3 classes
INFO:src.evaluate:ModelEvaluator initialized with 3 classes
Found 9 images belonging to 3 classes.
2026-12-29 16:50:32,350 - src.evaluate - INFO - Starting model evaluation...
INFO:src.evaluate:Starting model evaluation...
2026-12-29 16:51:11,495 - src.evaluate - INFO - Evaluation Results:
INFO:src.evaluate:Evaluation Results:
2026-12-29 16:51:11,499 - src.evaluate - INFO -   Accuracy:  0.4444
INFO:src.evaluate:  Accuracy:  0.4444
2026-12-29 16:51:11,500 - src.evaluate - INFO -   Precision: 0.3095
INFO:src.evaluate:  Precision: 0.3095
2026-12-29 16:51:11,502 - src.evaluate - INFO -   Recall:    0.4444
INFO:src.evaluate:  Recall:    0.4444
2026-12-29 16:51:11,503 - src.evaluate - INFO -   F1-Score:  0.3333
INFO:src.evaluate:  F1-Score:  0.3333
2026-12-29 16:51:11,510 - src.evaluate - INFO - 
================================================================================
INFO:src.evaluate:
================================================================================
2026-12-29 16:51:11,511 - src.evaluate - INFO - Classification Report:
INFO:src.evaluate:Classification Report:
2026-12-29 16:51:11,512 - src.evaluate - INFO - ================================================================================
              precision    recall  f1-score   support

    lung_aca       0.43      1.00      0.60         3
      lung_n       0.00      0.00      0.00         3
    lung_scc       0.50      0.33      0.40         3

    accuracy                           0.44         9
   macro avg       0.31      0.44      0.33         9
weighted avg       0.31      0.44      0.33         9

INFO:src.evaluate:================================================================================
              precision    recall  f1-score   support

    lung_aca       0.43      1.00      0.60         3
      lung_n       0.00      0.00      0.00         3
    lung_scc       0.50      0.33      0.40         3

    accuracy                           0.44         9
   macro avg       0.31      0.44      0.33         9
weighted avg       0.31      0.44      0.33         9

2026-12-29 16:51:11,513 - src.evaluate - INFO - ================================================================================

INFO:src.evaluate:================================================================================

2026-12-29 16:51:14,620 - src.evaluate - INFO - Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164957_evaluate_d11bd023/results/confusion_matrix.png
INFO:src.evaluate:Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164957_evaluate_d11bd023/results/confusion_matrix.png
2026-12-29 16:51:17,780 - src.evaluate - INFO - Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164957_evaluate_d11bd023/results/metrics.png
INFO:src.evaluate:Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164957_evaluate_d11bd023/results/metrics.png
2026-12-29 16:51:17,794 - __main__ - INFO - Evaluation completed!
INFO:__main__:Evaluation completed!
