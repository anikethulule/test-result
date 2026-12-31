ung_cancer_classification$ python main.py train --model cnn --opochs 10 --batch_size 8 --train_dir data/exploratory/train/ --val_dir data/exploratory/val/ --output_dir "run/full_cnn_batch8_$(date +%Y%m%d_%H%M%S)"
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798698946.292936     960 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
I0000 00:00:1798698947.479977     960 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798698985.013654     960 port.cc:153] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
usage: main.py [-h] {train,evaluate,predict,prepare} ...
main.py: error: unrecognized arguments: --opochs 10
(.venv-linux) tejal@Tejal:/mnt/d/lung_cancer_classification/lung_cancer_classification$ 
