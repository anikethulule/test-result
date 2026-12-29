<img width="698" height="239" alt="image" src="https://github.com/user-attachments/assets/16853100-8d2a-4682-84a7-efd9314c5b50" />
<img width="689" height="479" alt="image" src="https://github.com/user-attachments/assets/cecebd19-dd3e-4020-984c-2b8bd2f58cff" />

<img width="698" height="239" alt="image" src="https://github.com/user-attachments/assets/3ef96e6e-e058-40dd-9128-b33f624ecd3a" />

WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798556884.752222   10907 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798556885.379282   10907 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798556912.103435   10907 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 15:08:52,679 - __main__ - INFO - Starting model evaluation...
E0000 00:00:1798556932.829877   10907 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.
2026-12-29 15:08:55,397 - __main__ - INFO - Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/models/best_resnet50_model.h5
INFO:__main__:Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/models/best_resnet50_model.h5
2026-12-29 15:08:55,400 - src.evaluate - INFO - ModelEvaluator initialized with 3 classes
INFO:src.evaluate:ModelEvaluator initialized with 3 classes
Found 9 images belonging to 3 classes.
2026-12-29 15:08:55,436 - src.evaluate - INFO - Starting model evaluation...
INFO:src.evaluate:Starting model evaluation...
2026-12-29 15:14:02,608 - src.evaluate - INFO - Evaluation Results:
INFO:src.evaluate:Evaluation Results:
2026-12-29 15:14:02,612 - src.evaluate - INFO -   Accuracy:  0.6667
INFO:src.evaluate:  Accuracy:  0.6667
2026-12-29 15:14:02,614 - src.evaluate - INFO -   Precision: 0.4500
INFO:src.evaluate:  Precision: 0.4500
2026-12-29 15:14:02,617 - src.evaluate - INFO -   Recall:    0.6667
INFO:src.evaluate:  Recall:    0.6667
2026-12-29 15:14:02,620 - src.evaluate - INFO -   F1-Score:  0.5357
INFO:src.evaluate:  F1-Score:  0.5357
2026-12-29 15:14:02,636 - src.evaluate - INFO - 
================================================================================
INFO:src.evaluate:
================================================================================
2026-12-29 15:14:02,640 - src.evaluate - INFO - Classification Report:
INFO:src.evaluate:Classification Report:
2026-12-29 15:14:02,643 - src.evaluate - INFO - ================================================================================
              precision    recall  f1-score   support

    lung_aca       0.00      0.00      0.00         3
      lung_n       0.75      1.00      0.86         3
    lung_scc       0.60      1.00      0.75         3

    accuracy                           0.67         9
   macro avg       0.45      0.67      0.54         9
weighted avg       0.45      0.67      0.54         9

INFO:src.evaluate:================================================================================
              precision    recall  f1-score   support

    lung_aca       0.00      0.00      0.00         3
      lung_n       0.75      1.00      0.86         3
    lung_scc       0.60      1.00      0.75         3

    accuracy                           0.67         9
   macro avg       0.45      0.67      0.54         9
weighted avg       0.45      0.67      0.54         9

2026-12-29 15:14:02,646 - src.evaluate - INFO - ================================================================================

INFO:src.evaluate:================================================================================

2026-12-29 15:14:08,439 - src.evaluate - INFO - Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_150800_evaluate_db4b040f/results/confusion_matrix.png
INFO:src.evaluate:Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_150800_evaluate_db4b040f/results/confusion_matrix.png
2026-12-29 15:14:15,057 - src.evaluate - INFO - Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_150800_evaluate_db4b040f/results/metrics.png
INFO:src.evaluate:Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_150800_evaluate_db4b040f/results/metrics.png
2026-12-29 15:14:15,067 - __main__ - INFO - Evaluation completed!
INFO:__main__:Evaluation completed!
