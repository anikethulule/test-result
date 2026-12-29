Evaluate completed.


Confusion Matrix


Metrics

Task folder: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_141532_evaluate_d3c42cad

WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798553735.822253    7956 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798553736.399747    7956 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798553753.121012    7956 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 14:16:05,671 - __main__ - INFO - Starting model evaluation...
E0000 00:00:1798553765.742575    7956 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: === 
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

WARNING:absl:Compiled the loaded model, but the compiled metrics have yet to be built. `model.compile_metrics` will be empty until you train or evaluate the model.
2026-12-29 14:16:07,097 - __main__ - INFO - Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/models/best_resnet50_model.h5
INFO:__main__:Model loaded from: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/models/best_resnet50_model.h5
2026-12-29 14:16:07,099 - src.evaluate - INFO - ModelEvaluator initialized with 3 classes
INFO:src.evaluate:ModelEvaluator initialized with 3 classes
Found 9 images belonging to 3 classes.
2026-12-29 14:16:07,121 - src.evaluate - INFO - Starting model evaluation...
INFO:src.evaluate:Starting model evaluation...
2026-12-29 14:21:08,007 - src.evaluate - INFO - Evaluation Results:
INFO:src.evaluate:Evaluation Results:
2026-12-29 14:21:08,008 - src.evaluate - INFO -   Accuracy:  0.5556
INFO:src.evaluate:  Accuracy:  0.5556
2026-12-29 14:21:08,009 - src.evaluate - INFO -   Precision: 0.6444
INFO:src.evaluate:  Precision: 0.6444
2026-12-29 14:21:08,010 - src.evaluate - INFO -   Recall:    0.5556
INFO:src.evaluate:  Recall:    0.5556
2026-12-29 14:21:08,012 - src.evaluate - INFO -   F1-Score:  0.5278
INFO:src.evaluate:  F1-Score:  0.5278
2026-12-29 14:21:08,019 - src.evaluate - INFO - 
================================================================================
INFO:src.evaluate:
================================================================================
2026-12-29 14:21:08,023 - src.evaluate - INFO - Classification Report:
INFO:src.evaluate:Classification Report:
2026-12-29 14:21:08,025 - src.evaluate - INFO - ================================================================================
              precision    recall  f1-score   support

    lung_aca       0.33      0.33      0.33         3
      lung_n       0.60      1.00      0.75         3
    lung_scc       1.00      0.33      0.50         3

    accuracy                           0.56         9
   macro avg       0.64      0.56      0.53         9
weighted avg       0.64      0.56      0.53         9

INFO:src.evaluate:================================================================================
              precision    recall  f1-score   support

    lung_aca       0.33      0.33      0.33         3
      lung_n       0.60      1.00      0.75         3
    lung_scc       1.00      0.33      0.50         3

    accuracy                           0.56         9
   macro avg       0.64      0.56      0.53         9
weighted avg       0.64      0.56      0.53         9

2026-12-29 14:21:08,029 - src.evaluate - INFO - ================================================================================

INFO:src.evaluate:================================================================================

2026-12-29 14:21:11,628 - src.evaluate - INFO - Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_141532_evaluate_d3c42cad/results/confusion_matrix.png
INFO:src.evaluate:Confusion matrix saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_141532_evaluate_d3c42cad/results/confusion_matrix.png
2026-12-29 14:21:16,492 - src.evaluate - INFO - Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_141532_evaluate_d3c42cad/results/metrics.png
INFO:src.evaluate:Metrics plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_141532_evaluate_d3c42cad/results/metrics.png
2026-12-29 14:21:16,502 - __main__ - INFO - Evaluation completed!
INFO:__main__:Evaluation completed!
