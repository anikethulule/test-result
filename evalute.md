<img width="710" height="471" alt="image" src="https://github.com/user-attachments/assets/f65ba2ce-5478-4325-8605-76d3218e3d73" />
<img width="759" height="269" alt="image" src="https://github.com/user-attachments/assets/061efe33-7ca2-429a-a303-1e3b8f988b98" />
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798564416.363496   15591 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798564416.904837   15591 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798564432.390676   15591 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 17:14:05,787 - __main__ - INFO - Starting model evaluation...
E0000 00:00:1798564445.858447   15591 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.
2026-12-29 17:14:07,443 - __main__ - INFO - Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/models/best_resnet50_model.h5
INFO:__main__:Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/models/best_resnet50_model.h5
2026-12-29 17:14:07,446 - src.evaluate - INFO - ModelEvaluator initialized with 3 classes
INFO:src.evaluate:ModelEvaluator initialized with 3 classes
Found 9 images belonging to 3 classes.
2026-12-29 17:14:07,479 - src.evaluate - INFO - Starting model evaluation...
INFO:src.evaluate:Starting model evaluation...
2026-12-29 17:18:45,722 - src.evaluate - INFO - Evaluation Results:
INFO:src.evaluate:Evaluation Results:
2026-12-29 17:18:45,728 - src.evaluate - INFO -   Accuracy:  0.6667
INFO:src.evaluate:  Accuracy:  0.6667
2026-12-29 17:18:45,731 - src.evaluate - INFO -   Precision: 0.5000
INFO:src.evaluate:  Precision: 0.5000
2026-12-29 17:18:45,738 - src.evaluate - INFO -   Recall:    0.6667
INFO:src.evaluate:  Recall:    0.6667
2026-12-29 17:18:45,740 - src.evaluate - INFO -   F1-Score:  0.5556
INFO:src.evaluate:  F1-Score:  0.5556
2026-12-29 17:18:45,751 - src.evaluate - INFO - 
================================================================================
INFO:src.evaluate:
================================================================================
2026-12-29 17:18:45,756 - src.evaluate - INFO - Classification Report:
INFO:src.evaluate:Classification Report:
2026-12-29 17:18:45,760 - src.evaluate - INFO - ================================================================================
              precision    recall  f1-score   support

    lung_aca       0.50      1.00      0.67         3
      lung_n       1.00      1.00      1.00         3
    lung_scc       0.00      0.00      0.00         3

    accuracy                           0.67         9
   macro avg       0.50      0.67      0.56         9
weighted avg       0.50      0.67      0.56         9

INFO:src.evaluate:================================================================================
              precision    recall  f1-score   support

    lung_aca       0.50      1.00      0.67         3
      lung_n       1.00      1.00      1.00         3
    lung_scc       0.00      0.00      0.00         3

    accuracy                           0.67         9
   macro avg       0.50      0.67      0.56         9
weighted avg       0.50      0.67      0.56         9

2026-12-29 17:18:45,763 - src.evaluate - INFO - ================================================================================

INFO:src.evaluate:================================================================================

2026-12-29 17:18:48,735 - src.evaluate - INFO - Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_171333_evaluate_f3f2b5a2/results/confusion_matrix.png
INFO:src.evaluate:Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_171333_evaluate_f3f2b5a2/results/confusion_matrix.png
2026-12-29 17:18:51,992 - src.evaluate - INFO - Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_171333_evaluate_f3f2b5a2/results/metrics.png
INFO:src.evaluate:Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_171333_evaluate_f3f2b5a2/results/metrics.png
2026-12-29 17:18:51,998 - __main__ - INFO - Evaluation completed!
INFO:__main__:Evaluation completed!
