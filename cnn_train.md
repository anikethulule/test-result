Activity
Task failed with exit code 1. See the log below.

Task folder: /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_153108_train_9e383db7


8/9 ━━━━━━━━━━━━━━━━━━━━ 4s 5s/step - accuracy: 0.3750 - loss: 1.8531
9/9 ━━━━━━━━━━━━━━━━━━━━ 0s 5s/step - accuracy: 0.3333 - loss: 1.7825
Epoch 1: val_accuracy improved from None to 0.33333, saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_153108_train_9e383db7/models/best_cnn_model.h5
WARNING:absl:You are saving your model as an HDF5 file via `model.save()` or `keras.saving.save_model(model)`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')` or `keras.saving.save_model(model, 'my_model.keras')`. 

Epoch 1: finished saving model to /mnt/d/lung_cancer_classification/lung_cancer_classification/runs/20261229_153108_train_9e383db7/models/best_cnn_model.h5
W0000 00:00:1798558429.054371   12073 bfc_allocator.cc:598] Allocator (mklcpu) ran out of memory trying to allocate 7.50GiB (rounded to 8053063680) from the lower end requested by op OneHot
If this is caused by memory fragmentation, the environment variable 'TF_GPU_ALLOCATOR=cuda_malloc_async' may improve the situation.
Current allocation summary follows.
I0000 00:00:1798558429.059928   12073 bfc_allocator.cc:1385] BFCAllocator dump for mklcpu
I0000 00:00:1798558429.064919   12073 bfc_allocator.cc:1392] Bin (256): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.066436   12073 bfc_allocator.cc:1392] Bin (512): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.068187   12073 bfc_allocator.cc:1392] Bin (1024): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.069468   12073 bfc_allocator.cc:1392] Bin (2048): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.071290   12073 bfc_allocator.cc:1392] Bin (4096): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.072691   12073 bfc_allocator.cc:1392] Bin (8192): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.074216   12073 bfc_allocator.cc:1392] Bin (16384): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.076080   12073 bfc_allocator.cc:1392] Bin (32768): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.077395   12073 bfc_allocator.cc:1392] Bin (65536): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.078925   12073 bfc_allocator.cc:1392] Bin (131072): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.079994   12073 bfc_allocator.cc:1392] Bin (262144): 	Total Chunks: 3, Chunks in use: 3. 864.0KiB allocated for chunks. 864.0KiB in use in bin. 864.0KiB client-requested in use in bin.
I0000 00:00:1798558429.081134   12073 bfc_allocator.cc:1392] Bin (524288): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.082096   12073 bfc_allocator.cc:1392] Bin (1048576): 	Total Chunks: 1, Chunks in use: 0. 1.44MiB allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.083925   12073 bfc_allocator.cc:1392] Bin (2097152): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.084901   12073 bfc_allocator.cc:1392] Bin (4194304): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.086137   12073 bfc_allocator.cc:1392] Bin (8388608): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.087330   12073 bfc_allocator.cc:1392] Bin (16777216): 	Total Chunks: 0, Chunks in use: 0. 0B allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.088405   12073 bfc_allocator.cc:1392] Bin (33554432): 	Total Chunks: 1, Chunks in use: 0. 45.03MiB allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.089567   12073 bfc_allocator.cc:1392] Bin (67108864): 	Total Chunks: 1, Chunks in use: 0. 82.69MiB allocated for chunks. 0B in use in bin. 0B client-requested in use in bin.
I0000 00:00:1798558429.090678   12073 bfc_allocator.cc:1392] Bin (134217728): 	Total Chunks: 5, Chunks in use: 5. 640.00MiB allocated for chunks. 640.00MiB in use in bin. 640.00MiB client-requested in use in bin.
I0000 00:00:1798558429.091791   12073 bfc_allocator.cc:1392] Bin (268435456): 	Total Chunks: 3, Chunks in use: 2. 1.25GiB allocated for chunks. 512.00MiB in use in bin. 512.00MiB client-requested in use in bin.
I0000 00:00:1798558429.092933   12073 bfc_allocator.cc:1408] Bin for 7.50GiB was 256.00MiB, Chunk State: 
I0000 00:00:1798558429.093990   12073 bfc_allocator.cc:1414]   Size: 768.00MiB | Requested Size: 256.00MiB | in_use: 0 | bin_num: 20, prev:   Size: 128.00MiB | Requested Size: 128.00MiB | in_use: 1 | bin_num: -1
I0000 00:00:1798558429.095131   12073 bfc_allocator.cc:1421] Next region of size 2097152
I0000 00:00:1798558429.096262   12073 bfc_allocator.cc:1447] InUse at 1858bb00 of size 294912 tag lower next 8
I0000 00:00:1798558429.097364   12073 bfc_allocator.cc:1447] InUse at 185d3b00 of size 294912 tag lower next 2
I0000 00:00:1798558429.098432   12073 bfc_allocator.cc:1447] Free  at 1861bb00 of size 1507328 tag lower next 18446744073709551615
I0000 00:00:1798558429.099604   12073 bfc_allocator.cc:1421] Next region of size 1073741824
I0000 00:00:1798558429.100574   12073 bfc_allocator.cc:1447] InUse at 74beabffd100 of size 134217728 tag lower next 21
I0000 00:00:1798558429.102071   12073 bfc_allocator.cc:1447] InUse at 74beb3ffd100 of size 134217728 tag lower next 25
I0000 00:00:1798558429.103442   12073 bfc_allocator.cc:1447] Free  at 74bebbffd100 of size 805306368 tag lower next 18446744073709551615
I0000 00:00:1798558429.104449   12073 bfc_allocator.cc:1421] Next region of size 536870912
I0000 00:00:1798558429.105573   12073 bfc_allocator.cc:1447] InUse at 74bfa3fff100 of size 268435456 tag lower next 14
I0000 00:00:1798558429.106677   12073 bfc_allocator.cc:1447] InUse at 74bfb3fff100 of size 268435456 tag lower next 18446744073709551615
I0000 00:00:1798558429.107739   12073 bfc_allocator.cc:1421] Next region of size 268435456
I0000 00:00:1798558429.108722   12073 bfc_allocator.cc:1447] InUse at 74c03bffd100 of size 134217728 tag lower next 6
I0000 00:00:1798558429.109816   12073 bfc_allocator.cc:1447] Free  at 74c043ffd100 of size 47218688 tag lower next 30
I0000 00:00:1798558429.110917   12073 bfc_allocator.cc:1447] InUse at 74c046d05100 of size 294912 tag lower next 31
I0000 00:00:1798558429.112030   12073 bfc_allocator.cc:1447] Free  at 74c046d4d100 of size 86704128 tag lower next 18446744073709551615
I0000 00:00:1798558429.113169   12073 bfc_allocator.cc:1421] Next region of size 134217728
I0000 00:00:1798558429.114303   12073 bfc_allocator.cc:1447] InUse at 74c04bffe100 of size 134217728 tag lower next 18446744073709551615
I0000 00:00:1798558429.115636   12073 bfc_allocator.cc:1421] Next region of size 134217728
I0000 00:00:1798558429.116550   12073 bfc_allocator.cc:1447] InUse at 74c053fff100 of size 134217728 tag lower next 18446744073709551615
I0000 00:00:1798558429.117604   12073 bfc_allocator.cc:1452]      Summary of in-use Chunks by size: 
I0000 00:00:1798558429.118592   12073 bfc_allocator.cc:1455] 3 Chunks of size 294912 totalling 864.0KiB
I0000 00:00:1798558429.119722   12073 bfc_allocator.cc:1455] 5 Chunks of size 134217728 totalling 640.00MiB
I0000 00:00:1798558429.120846   12073 bfc_allocator.cc:1455] 2 Chunks of size 268435456 totalling 512.00MiB
I0000 00:00:1798558429.121974   12073 bfc_allocator.cc:1475] Sum Total of in-use chunks: 1.12GiB
I0000 00:00:1798558429.122992   12073 bfc_allocator.cc:1477] Allocator memory summary: rounded request 7.50GiB, total free in pool 897.16MiB, largest free chunk usable by lower end 768.00MiB, unallocated bytes 5.61GiB, pool size 2.00GiB, pool limit 7.62GiB
I0000 00:00:1798558429.124072   12073 bfc_allocator.cc:1499] Allocator region growth hint: next region allocation target 2.00GiB (growth enabled).
I0000 00:00:1798558429.125155   12073 bfc_allocator.cc:1508] Stats: 
Limit:                         7.62GiB
InUse:                         1.12GiB
MaxInUse:                      1.38GiB
NumAllocs:                         615
MaxAllocSize:                256.00MiB
Reserved:                           0B
PeakReserved:                       0B
PeakAllocated:                     1.38GiB
LargestFreeBlock:            768.00MiB

W0000 00:00:1798558429.126300   12073 bfc_allocator.cc:609] *************_____________________________________********************************_*___*************
W0000 00:00:1798558429.127355   12073 op_kernel.cc:1934] OP_REQUIRES failed at one_hot_op.cc:101 : RESOURCE_EXHAUSTED: OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu
=== Source Location Trace: === 
tensorflow/core/framework/op_kernel.cc:791

W0000 00:00:1798558429.128504   12073 local_rendezvous.cc:461] Local rendezvous is aborting with status: RESOURCE_EXHAUSTED: OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu
=== Source Location Trace: === 
tensorflow/core/framework/op_kernel.cc:791
tensorflow/core/common_runtime/single_threaded_executor.cc:449
tensorflow/core/common_runtime/function.cc:1418

2026-12-29 15:33:49,130 - src.train - ERROR - Training failed: {{function_node __wrapped__OneHot_device_/job:localhost/replica:0/task:0/device:CPU:0}} OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu [Op:OneHot] name: 
ERROR:src.train:Training failed: {{function_node __wrapped__OneHot_device_/job:localhost/replica:0/task:0/device:CPU:0}} OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu [Op:OneHot] name: 
2026-12-29 15:33:49,134 - __main__ - ERROR - Training failed: {{function_node __wrapped__OneHot_device_/job:localhost/replica:0/task:0/device:CPU:0}} OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu [Op:OneHot] name: 
ERROR:__main__:Training failed: {{function_node __wrapped__OneHot_device_/job:localhost/replica:0/task:0/device:CPU:0}} OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu [Op:OneHot] name: 
2026-12-29 15:33:49,137 - __main__ - ERROR - Error: {{function_node __wrapped__OneHot_device_/job:localhost/replica:0/task:0/device:CPU:0}} OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu [Op:OneHot] name: 
ERROR:__main__:Error: {{function_node __wrapped__OneHot_device_/job:localhost/replica:0/task:0/device:CPU:0}} OOM when allocating tensor with shape[33554432,30] and type double on /job:localhost/replica:0/task:0/device:CPU:0 by allocator mklcpu [Op:OneHot] name: 
