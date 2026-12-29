nitializeLog() is called are written to STDERR
I0000 00:00:1798563770.482138   15042 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2026-12-29 17:03:03,744 - __main__ - INFO - Starting model training...
2026-12-29 17:03:03,746 - src.train - INFO - TrainingPipeline initialized - Model: resnet50, Size: 256x256, Classes: 3
2026-12-29 17:03:03,752 - src.train - INFO - ================================================================================
2026-12-29 17:03:03,753 - src.train - INFO - Starting training - Model: resnet50, Epochs: 1, Batch: 1
2026-12-29 17:03:03,754 - src.train - INFO - ================================================================================
E0000 00:00:1798563783.757074   15042 cuda_platform.cc:57] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
=== Source Location Trace: ===
external/xla/xla/stream_executor/cuda/cuda_status.cc:50

2026-12-29 17:03:03,758 - src.train - INFO - TensorFlow 2.22.1; detected GPU devices: []
2026-12-29 17:03:03,759 - src.train - WARNING - No TensorFlow GPU detected. CPU training may be slow.
2026-12-29 17:03:03,760 - src.train - INFO - Visible CPU count: 12; TensorFlow threads (0=automatic): intra=0, inter=0
2026-12-29 17:03:04,913 - src.train - INFO - Model created successfully - Type: resnet50
2026-12-29 17:03:04,921 - src.train - INFO - Model compiled successfully
2026-12-29 17:03:04,923 - src.train - INFO - 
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
2026-12-29 17:03:04,944 - src.train - INFO - Data augmentation generators created
2026-12-29 17:03:04,945 - src.train - INFO - Loading training data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/train
Found 9 images belonging to 3 classes.
2026-12-29 17:03:04,967 - src.train - INFO - Loading validation data from: /mnt/d/lung_cancer_classification/lung_cancer_classification/data/demo/val
Found 9 images belonging to 3 classes.
2026-12-29 17:03:04,984 - src.train - INFO - Classes: ['lung_aca', 'lung_n', 'lung_scc']
2026-12-29 17:03:04,985 - src.train - INFO - Training samples: 9
2026-12-29 17:03:04,986 - src.train - INFO - Validation samples: 9
2026-12-29 17:03:04,987 - src.train - INFO - Callbacks configured
2026-12-29 17:03:04,996 - src.train - INFO - 
Training for 1 epochs...
I0000 00:00:1798563785.335339   15042 generator_dataset_op.cc:213] Memory patch applied: M_TRIM_THRESHOLD=128 kb was set.

1/9 ━━━━━━━━━━━━━━━━━━━━ 3:27 26s/step - accuracy: 0.0000e+00 - loss: 3.9868W0000 00:00:1798563811.267665   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563785368918547 in buffer 'PrefetchDataset/_4' sat unconsumed for 25.8693 seconds!

2/9 ━━━━━━━━━━━━━━━━━━━━ 2:52 25s/step - accuracy: 0.0000e+00 - loss: 2.8529W0000 00:00:1798563835.908202   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563811270809263 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.5304 seconds!

3/9 ━━━━━━━━━━━━━━━━━━━━ 2:28 25s/step - accuracy: 0.0000e+00 - loss: 2.4230W0000 00:00:1798563860.829787   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563835909149578 in buffer 'PrefetchDataset/_4' sat unconsumed for 24.8883 seconds!

4/9 ━━━━━━━━━━━━━━━━━━━━ 2:05 25s/step - accuracy: 0.2500 - loss: 1.9521    W0000 00:00:1798563886.289133   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563860830782713 in buffer 'PrefetchDataset/_4' sat unconsumed for 25.4114 seconds!

5/9 ━━━━━━━━━━━━━━━━━━━━ 1:41 25s/step - accuracy: 0.4000 - loss: 1.6966W0000 00:00:1798563913.018944   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563886290415834 in buffer 'PrefetchDataset/_4' sat unconsumed for 26.6168 seconds!

6/9 ━━━━━━━━━━━━━━━━━━━━ 1:16 26s/step - accuracy: 0.3333 - loss: 1.8071W0000 00:00:1798563939.547897   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563913019796401 in buffer 'PrefetchDataset/_4' sat unconsumed for 26.4974 seconds!

7/9 ━━━━━━━━━━━━━━━━━━━━ 51s 26s/step - accuracy: 0.2857 - loss: 1.8144 W0000 00:00:1798563966.280378   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563939548846230 in buffer 'PrefetchDataset/_4' sat unconsumed for 26.683 seconds!

8/9 ━━━━━━━━━━━━━━━━━━━━ 26s 26s/step - accuracy: 0.2500 - loss: 2.1621W0000 00:00:1798563993.476991   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798563966281453120 in buffer 'PrefetchDataset/_4' sat unconsumed for 27.1156 seconds!

9/9 ━━━━━━━━━━━━━━━━━━━━ 0s 26s/step - accuracy: 0.2222 - loss: 2.2825 W0000 00:00:1798564050.875873   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564022081108955 in buffer 'PrefetchDataset/_4' sat unconsumed for 28.7713 seconds!
W0000 00:00:1798564079.486542   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564050877062883 in buffer 'PrefetchDataset/_4' sat unconsumed for 28.5829 seconds!
W0000 00:00:1798564110.830326   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564079487777573 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.3253 seconds!
W0000 00:00:1798564141.231928   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564110831613838 in buffer 'PrefetchDataset/_4' sat unconsumed for 30.3698 seconds!
W0000 00:00:1798564171.713938   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564141233075070 in buffer 'PrefetchDataset/_4' sat unconsumed for 30.454 seconds!
W0000 00:00:1798564202.793819   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564171715095963 in buffer 'PrefetchDataset/_4' sat unconsumed for 31.0339 seconds!
W0000 00:00:1798564235.104921   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564202794906958 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.2688 seconds!
W0000 00:00:1798564267.486372   15042 prefetch_dataset_op.cc:476] SEVERE STARVATION: Element UID 1798564235106048184 in buffer 'PrefetchDataset/_4' sat unconsumed for 32.3382 seconds!

Epoch 1: val_accuracy improved from None to 0.66667, saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/models/best_resnet50_model.h5
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 

Epoch 1: finished saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/models/best_resnet50_model.h5

9/9 ━━━━━━━━━━━━━━━━━━━━ 517s 61s/step - accuracy: 0.2222 - loss: 2.2825 - val_accuracy: 0.6667 - val_loss: 1.5119 - learning_rate: 0.0010
Restoring model weights from the end of the best epoch: 1.
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 
2026-12-29 17:11:43,517 - src.train - INFO - Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/models/resnet50_final_model.h5
INFO:src.train:Final model saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/models/resnet50_final_model.h5
2026-12-29 17:11:43,520 - src.train - INFO - Plotting training history...
INFO:src.train:Plotting training history...
2026-12-29 17:11:48,089 - src.train - INFO - Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/results/resnet50_training_history.png
INFO:src.train:Training history plot saved to: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_170231_train_9995a1f2/results/resnet50_training_history.png
2026-12-29 17:11:48,091 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 17:11:48,092 - src.train - INFO - Training completed successfully!
INFO:src.train:Training completed successfully!
2026-12-29 17:11:48,092 - src.train - INFO - ================================================================================
INFO:src.train:================================================================================
2026-12-29 17:11:48,095 - __main__ - INFO - Model training completed!
INFO:__main__:Model training completed!
