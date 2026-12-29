WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798562796.830399   13850 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798562797.377693   13850 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798562812.888671   13850 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 16:47:05,129 - __main__ - INFO - Starting model training...
2026-12-29 16:47:05,130 - src.train - INFO - TrainingPipeline initialized - Model: cnn, Size: 256x256, Classes: 3
2026-12-29 16:47:05,133 - src.train - INFO - ================================================================================
2026-12-29 16:47:05,134 - src.train - INFO - Starting training - Model: cnn, Epochs: 1, Batch: 1
2026-12-29 16:47:05,134 - src.train - INFO - ================================================================================
E0000 00:00:1798562825.136714   13850 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

2026-12-29 16:47:05,137 - src.train - INFO - TensorFlow 2.22.1; detected GPU devices: []
2026-12-29 16:47:05,138 - src.train - WARNING - No TensorFlow GPU detected. CPU training may be slow.
2026-12-29 16:47:05,138 - src.train - INFO - Visible CPU count: 12; TensorFlow threads (0=automatic): intra=0, inter=0
2026-12-29 16:47:05,420 - src.train - INFO - Model created successfully - Type: cnn
2026-12-29 16:47:05,429 - src.train - INFO - Model compiled successfully
2026-12-29 16:47:05,431 - src.train - INFO - 
Model Summary:
Model: "sequential"
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ conv2d (Conv2D)                 │ (None, 256, 256, 32)   │         2,432 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ batch_normalization             │ (None, 256, 256, 32)   │           128 │
│ (BatchNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d (MaxPooling2D)    │ (None, 128, 128, 32)   │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout (Dropout)               │ (None, 128, 128, 32)   │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ conv2d_1 (Conv2D)               │ (None, 128, 128, 64)   │        18,496 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ batch_normalization_1           │ (None, 128, 128, 64)   │           256 │
│ (BatchNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d_1 (MaxPooling2D)  │ (None, 64, 64, 64)     │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_1 (Dropout)             │ (None, 64, 64, 64)     │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ conv2d_2 (Conv2D)               │ (None, 64, 64, 128)    │        73,856 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ batch_normalization_2           │ (None, 64, 64, 128)    │           512 │
│ (BatchNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d_2 (MaxPooling2D)  │ (None, 32, 32, 128)    │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_2 (Dropout)             │ (None, 32, 32, 128)    │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ flatten (Flatten)               │ (None, 131072)         │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense (Dense)                   │ (None, 256)            │    33,554,688 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ layer_normalization             │ (None, 256)            │           512 │
│ (LayerNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_3 (Dropout)             │ (None, 256)            │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_1 (Dense)                 │ (None, 128)            │        32,896 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ layer_normalization_1           │ (None, 128)            │           256 │
│ (LayerNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_4 (Dropout)             │ (None, 128)            │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_2 (Dense)                 │ (None, 3)              │           387 │
└─────────────────────────────────┴────────────────────────┴───────────────┘
 Total params: 33,684,419 (128.50 MB)
 Trainable params: 33,683,971 (128.49 MB)
 Non-trainable params: 448 (1.75 KB)
2026-12-29 16:47:05,452 - src.train - INFO - Data augmentation generators created
2026-12-29 16:47:05,453 - src.train - INFO - Loading training data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/train
Found 9 images belonging to 3 classes.
2026-12-29 16:47:05,470 - src.train - INFO - Loading validation data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/val
Found 9 images belonging to 3 classes.
2026-12-29 16:47:05,484 - src.train - INFO - Classes: ['lung_aca', 'lung_n', 'lung_scc']
2026-12-29 16:47:05,485 - src.train - INFO - Training samples: 9
2026-12-29 16:47:05,486 - src.train - INFO - Validation samples: 9
2026-12-29 16:47:05,486 - src.train - INFO - Callbacks configured
2026-12-29 16:47:05,493 - src.train - INFO - 
Training for 1 epochs...
I0000 00:00:1798562825.842097   13850 generator_dataset_op.cc:213] Memory patch applied: M_TRIM_THRESHOLD=128 kb was set.

1/9 ━━━━━━━━━━━━━━━━━━━━ 35s 4s/step - accuracy: 0.0000e+00 - loss: 1.3352
2/9 ━━━━━━━━━━━━━━━━━━━━ 25s 4s/step - accuracy: 0.0000e+00 - loss: 3.0846
3/9 ━━━━━━━━━━━━━━━━━━━━ 20s 3s/step - accuracy: 0.0000e+00 - loss: 2.7738
4/9 ━━━━━━━━━━━━━━━━━━━━ 17s 3s/step - accuracy: 0.0000e+00 - loss: 3.4132
5/9 ━━━━━━━━━━━━━━━━━━━━ 13s 3s/step - accuracy: 0.2000 - loss: 2.7339    
6/9 ━━━━━━━━━━━━━━━━━━━━ 10s 3s/step - accuracy: 0.1667 - loss: 2.9531
7/9 ━━━━━━━━━━━━━━━━━━━━ 7s 4s/step - accuracy: 0.1429 - loss: 3.5059 
8/9 ━━━━━━━━━━━━━━━━━━━━ 3s 4s/step - accuracy: 0.1250 - loss: 3.3518
9/9 ━━━━━━━━━━━━━━━━━━━━ 0s 4s/step - accuracy: 0.1111 - loss: 3.2695
Epoch 1: val_accuracy improved from None to 0.44444, saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/models/best_cnn_model.h5
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 

Epoch 1: finished saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/models/best_cnn_model.h5

9/9 ━━━━━━━━━━━━━━━━━━━━ 82s 10s/step - accuracy: 0.1111 - loss: 3.2695 - val_accuracy: 0.4444 - val_loss: 1.1027 - learning_rate: 0.0010
Restoring model weights from the end of the best epoch: 1.
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 
2026-12-29 16:48:30,937 - src.train - INFO - Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/models/cnn_final_model.h5
INFO:src.train:Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/models/cnn_final_model.h5
2026-12-29 16:48:30,939 - src.train - INFO - Plotting training history...
INFO:src.train:Plotting training history...
2026-12-29 16:48:36,151 - src.train - INFO - Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/results/cnn_training_history.png
INFO:src.train:Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_164633_train_368e94d3/results/cnn_training_history.png
2026-12-29 16:48:36,157 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 16:48:36,158 - src.train - INFO - Training completed successfully!
INFO:src.train:Training completed successfully!
2026-12-29 16:48:36,160 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 16:48:36,164 - __main__ - INFO - Model training completed!
INFO:__main__:Model training completed!
