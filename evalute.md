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
