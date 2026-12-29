====================================================
2026-12-29 14:06:35,569 - src.train - INFO - Starting training - Model: resnet50, Epochs: 1, Batch: 1
2026-12-29 14:06:35,570 - src.train - INFO - ================================================================================
E0000 00:00:1798553195.577178    7468 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: === 
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

2026-12-29 14:06:36,793 - src.train - INFO - Model created successfully - Type: resnet50
2026-12-29 14:06:36,803 - src.train - INFO - Model compiled successfully
2026-12-29 14:06:36,805 - src.train - INFO - 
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
│ batch_normalization             │ (None, 1024)           │         4,096 │
│ (BatchNormalization)            │                        │               │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout (Dropout)               │ (None, 1024)           │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_1 (Dense)                 │ (None, 512)            │       524,800 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ batch_normalization_1           │ (None, 512)            │         2,048 │
│ (BatchNormalization)            │                        │               │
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
 Total params: 26,381,443 (100.64 MB)
 Trainable params: 2,790,659 (10.65 MB)
 Non-trainable params: 23,590,784 (89.99 MB)
2026-12-29 14:06:36,828 - src.train - INFO - Data augmentation generators created
2026-12-29 14:06:36,829 - src.train - INFO - Loading training data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/train
Found 9 images belonging to 3 classes.
2026-12-29 14:06:36,856 - src.train - INFO - Loading validation data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/val
Found 9 images belonging to 3 classes.
2026-12-29 14:06:36,875 - src.train - INFO - Classes: ['lung_aca', 'lung_n', 'lung_scc']
2026-12-29 14:06:36,876 - src.train - INFO - Training samples: 9
2026-12-29 14:06:36,877 - src.train - INFO - Validation samples: 9
2026-12-29 14:06:36,878 - src.train - INFO - Callbacks configured
2026-12-29 14:06:36,887 - src.train - INFO - 
Training for 1 epochs...
I0000 00:00:1798553197.261754    7468 generator_dataset_op.cc:213] Memory patch applied: M_TRIM_THRESHOLD=128 kb was set.

1/9 ━━━━━━━━━━━━━━━━━━━━ 3:16 25s/step - accuracy: 0.0000e+00 - loss: 1.0986 - precision: 0.0000e+00 - recall: 0.0000e+00W0000 00:00:1798553221.825689    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553197296032461 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.5004 seconds!

2/9 ━━━━━━━━━━━━━━━━━━━━ 2:56 25s/step - accuracy: 0.0000e+00 - loss: 1.0989 - precision: 0.0000e+00 - recall: 0.0000e+00W0000 00:00:1798553247.054010    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553221827268091 in buffer 'PrefetchDataset/_4' sat unconsumed for 25.1732 seconds!

3/9 ━━━━━━━━━━━━━━━━━━━━ 2:29 25s/step - accuracy: 0.0000e+00 - loss: 1.0993 - precision: 0.0000e+00 - recall: 0.0000e+00W0000 00:00:1798553271.718193    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553247054924946 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.5928 seconds!

4/9 ━━━━━━━━━━━━━━━━━━━━ 2:03 25s/step - accuracy: 0.2500 - loss: 1.0988 - precision: 0.0000e+00 - recall: 0.0000e+00    W0000 00:00:1798553295.882824    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553271719294730 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.117 seconds!

5/9 ━━━━━━━━━━━━━━━━━━━━ 1:38 25s/step - accuracy: 0.2000 - loss: 1.0988 - precision: 0.0000e+00 - recall: 0.0000e+00W0000 00:00:1798553320.281850    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553295883801567 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.351 seconds!

6/9 ━━━━━━━━━━━━━━━━━━━━ 1:14 25s/step - accuracy: 0.1667 - loss: 1.0991 - precision: 0.0000e+00 - recall: 0.0000e+00W0000 00:00:1798553345.434369    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553320282926270 in buffer 'PrefetchDataset/_4' sat unconsumed for 25.1228 seconds!

7/9 ━━━━━━━━━━━━━━━━━━━━ 49s 25s/step - accuracy: 0.1429 - loss: 1.0990 - precision: 0.0000e+00 - recall: 0.0000e+00 W0000 00:00:1798553370.093438    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553345435289447 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.6277 seconds!

8/9 ━━━━━━━━━━━━━━━━━━━━ 24s 25s/step - accuracy: 0.2500 - loss: 1.0988 - precision: 0.0000e+00 - recall: 0.0000e+00W0000 00:00:1798553394.986596    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553370094547685 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.7728 seconds!

9/9 ━━━━━━━━━━━━━━━━━━━━ 0s 25s/step - accuracy: 0.2222 - loss: 1.0990 - precision: 0.0000e+00 - recall: 0.0000e+00 W0000 00:00:1798553447.816261    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553420246482836 in buffer 'PrefetchDataset/_4' sat unconsumed for 27.5476 seconds!
W0000 00:00:1798553473.165016    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553447817336348 in buffer 'PrefetchDataset/_4' sat unconsumed for 25.3321 seconds!
W0000 00:00:1798553499.101681    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553473165958652 in buffer 'PrefetchDataset/_4' sat unconsumed for 25.8872 seconds!
W0000 00:00:1798553525.468508    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553499102804217 in buffer 'PrefetchDataset/_4' sat unconsumed for 26.3487 seconds!
W0000 00:00:1798553552.909856    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553525469682890 in buffer 'PrefetchDataset/_4' sat unconsumed for 27.4172 seconds!
W0000 00:00:1798553579.707398    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553552911019842 in buffer 'PrefetchDataset/_4' sat unconsumed for 26.7752 seconds!
W0000 00:00:1798553607.393694    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553579708505878 in buffer 'PrefetchDataset/_4' sat unconsumed for 27.6633 seconds!
W0000 00:00:1798553635.880002    7468 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798553607394871506 in buffer 'PrefetchDataset/_4' sat unconsumed for 28.4608 seconds!

Epoch 1: val_accuracy improved from None to 0.55556, saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/models/best_resnet50_model.h5
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 

Epoch 1: finished saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/models/best_resnet50_model.h5

9/9 ━━━━━━━━━━━━━━━━━━━━ 470s 56s/step - accuracy: 0.2222 - loss: 1.0990 - precision: 0.0000e+00 - recall: 0.0000e+00 - val_accuracy: 0.5556 - val_loss: 1.0979 - val_precision: 1.0000 - val_recall: 0.1111 - learning_rate: 0.0010
Restoring model weights from the end of the best epoch: 1.
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 
2026-12-29 14:14:28,847 - src.train - INFO - Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/models/resnet50_final_model.h5
INFO:src.train:Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/models/resnet50_final_model.h5
2026-12-29 14:14:28,849 - src.train - INFO - Plotting training history...
INFO:src.train:Plotting training history...
2026-12-29 14:14:33,548 - src.train - INFO - Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/results/resnet50_training_history.png
INFO:src.train:Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_140604_train_fe349a7f/results/resnet50_training_history.png
2026-12-29 14:14:33,550 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 14:14:33,551 - src.train - INFO - Training completed successfully!
INFO:src.train:Training completed successfully!
2026-12-29 14:14:33,551 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 14:14:33,554 - __main__ - INFO - Model training completed!
INFO:__main__:Model training completed!
