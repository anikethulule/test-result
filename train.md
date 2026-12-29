g messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798555956.360446   10155 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 14:52:56,972 - __main__ - INFO - Starting model training...
2026-12-29 14:52:56,973 - src.train - INFO - TrainingPipeline initialized - Model: resnet50, Size: 256x256, Classes: 3
2026-12-29 14:52:56,980 - src.train - INFO - ================================================================================
2026-12-29 14:52:56,981 - src.train - INFO - Starting training - Model: resnet50, Epochs: 1, Batch: 1
2026-12-29 14:52:56,982 - src.train - INFO - ================================================================================
E0000 00:00:1798555976.986474   10155 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

2026-12-29 14:52:56,987 - src.train - INFO - TensorFlow 2.22.1; detected GPU devices: []
2026-12-29 14:52:56,989 - src.train - WARNING - No TensorFlow GPU detected. CPU training may be slow.
2026-12-29 14:52:56,990 - src.train - INFO - Visible CPU count: 12; TensorFlow threads (0=automatic): intra=0, inter=0
2026-12-29 14:52:59,285 - src.train - INFO - Model created successfully - Type: resnet50
2026-12-29 14:52:59,299 - src.train - INFO - Model compiled successfully
2026-12-29 14:52:59,302 - src.train - INFO - 
Model Summary:
Model: "sequential"
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ resnet50 (Functional)           │ (None, 8, 8, 2048)     │    23,587,712 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ global_average_pooling2d        │ (None, 2048)           │             0 │
│ (GlobalAveragePooling2D)        │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense (Dense)                   │ (None, 1024)           │     2,098,176 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ layer_normalization             │ (None, 1024)           │         2,048 │
│ (LayerNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout (Dropout)               │ (None, 1024)           │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_1 (Dense)                 │ (None, 512)            │       524,800 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ layer_normalization_1           │ (None, 512)            │         1,024 │
│ (LayerNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_1 (Dropout)             │ (None, 512)            │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_2 (Dense)                 │ (None, 256)            │       131,328 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_2 (Dropout)             │ (None, 256)            │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_3 (Dense)                 │ (None, 128)            │        32,896 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_4 (Dense)                 │ (None, 3)              │           387 │
└─────────────────────────────────┴────────────────────────┴───────────────┘
 Total params: 26,378,371 (100.63 MB)
 Trainable params: 2,790,659 (10.65 MB)
 Non-trainable params: 23,587,712 (89.98 MB)
2026-12-29 14:52:59,331 - src.train - INFO - Data augmentation generators created
2026-12-29 14:52:59,332 - src.train - INFO - Loading training data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/train
Found 9 images belonging to 3 classes.
2026-12-29 14:52:59,360 - src.train - INFO - Loading validation data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/val
Found 9 images belonging to 3 classes.
2026-12-29 14:52:59,382 - src.train - INFO - Classes: ['lung_aca', 'lung_n', 'lung_scc']
2026-12-29 14:52:59,384 - src.train - INFO - Training samples: 9
2026-12-29 14:52:59,386 - src.train - INFO - Validation samples: 9
2026-12-29 14:52:59,387 - src.train - INFO - Callbacks configured
2026-12-29 14:52:59,399 - src.train - INFO - 
Training for 1 epochs...
I0000 00:00:1798555979.931948   10155 generator_dataset_op.cc:213] Memory patch applied: M_TRIM_THRESHOLD=128 kb was set.

1/9 ━━━━━━━━━━━━━━━━━━━━ 4:54 37s/step - accuracy: 1.0000 - loss: 0.1737W0000 00:00:1798556016.700037   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798555979998423469 in buffer 'PrefetchDataset/_4' sat unconsumed for 36.6165 seconds!

2/9 ━━━━━━━━━━━━━━━━━━━━ 3:41 32s/step - accuracy: 1.0000 - loss: 0.3292W0000 00:00:1798556048.401156   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556016703156164 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.6022 seconds!

3/9 ━━━━━━━━━━━━━━━━━━━━ 3:10 32s/step - accuracy: 0.6667 - loss: 1.7640W0000 00:00:1798556080.215956   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556048402981952 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.7445 seconds!

4/9 ━━━━━━━━━━━━━━━━━━━━ 2:38 32s/step - accuracy: 0.5000 - loss: 2.1624W0000 00:00:1798556111.934797   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556080217664633 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.6553 seconds!

5/9 ━━━━━━━━━━━━━━━━━━━━ 2:07 32s/step - accuracy: 0.6000 - loss: 1.8362W0000 00:00:1798556144.455415   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556111936040453 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.4347 seconds!

6/9 ━━━━━━━━━━━━━━━━━━━━ 1:35 32s/step - accuracy: 0.5000 - loss: 2.0247W0000 00:00:1798556176.327137   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556144460787854 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.8244 seconds!

7/9 ━━━━━━━━━━━━━━━━━━━━ 1:03 32s/step - accuracy: 0.4286 - loss: 1.9958W0000 00:00:1798556208.589976   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556176328416586 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.1347 seconds!

8/9 ━━━━━━━━━━━━━━━━━━━━ 31s 32s/step - accuracy: 0.3750 - loss: 1.9728 W0000 00:00:1798556240.647057   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556208591588752 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.9847 seconds!

9/9 ━━━━━━━━━━━━━━━━━━━━ 0s 32s/step - accuracy: 0.4444 - loss: 1.8364 W0000 00:00:1798556309.447326   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556275341412516 in buffer 'PrefetchDataset/_4' sat unconsumed for 34.0583 seconds!
W0000 00:00:1798556341.829988   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556309448766023 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.3327 seconds!
W0000 00:00:1798556374.029647   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556341831389152 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.1675 seconds!
W0000 00:00:1798556406.280834   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556374030993174 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.225 seconds!
W0000 00:00:1798556439.221086   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556406283788464 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.8572 seconds!
W0000 00:00:1798556471.412507   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556439222618876 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.1352 seconds!
W0000 00:00:1798556503.616188   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556471414005850 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.1671 seconds!
W0000 00:00:1798556535.513621   10155 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798556503617499264 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.8447 seconds!

Epoch 1: val_accuracy improved from None to 0.66667, saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/models/best_resnet50_model.h5
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 

Epoch 1: finished saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/models/best_resnet50_model.h5

9/9 ━━━━━━━━━━━━━━━━━━━━ 598s 70s/step - accuracy: 0.4444 - loss: 1.8364 - val_accuracy: 0.6667 - val_loss: 1.0810 - learning_rate: 0.0010
Restoring model weights from the end of the best epoch: 1.
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 
2026-12-29 15:03:00,037 - src.train - INFO - Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/models/resnet50_final_model.h5
INFO:src.train:Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/models/resnet50_final_model.h5
2026-12-29 15:03:00,040 - src.train - INFO - Plotting training history...
INFO:src.train:Plotting training history...
2026-12-29 15:03:09,691 - src.train - INFO - Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/results/resnet50_training_history.png
INFO:src.train:Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_145200_train_95599ce3/results/resnet50_training_history.png
2026-12-29 15:03:09,694 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 15:03:09,696 - src.train - INFO - Training completed successfully!
INFO:src.train:Training completed successfully!
2026-12-29 15:03:09,698 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 15:03:09,702 - __main__ - INFO - Model training completed!
INFO:__main__:Model training completed!
