This page shows how to install `TensorFlow` on an `Apple M1` machine.

1. First, download `osx-arm64` platform for Apple Silicon [here](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh) and Run 
   ```
   ~/Downloads/Miniforge3-MacOSX-arm64.sh
   ``` 
   on terminal. This will install a conda environment with python and conda in it.

2. Download TensorFlow modified for macos [here](https://github.com/apple/tensorflow_macos/releases/download/v0.1alpha0/tensorflow_macos-0.1alpha0.tar.gz).
3. creat conda enviriment named `tf_env`:
   ```
   conda create --name tf_env python=3.8
   ```
   activate `tf_env` by :
   ```
   source activate tf_env
   ```
4. Install tensorflow:
   ```
   pip install --upgrade -t "/Users/lanez/miniforge3/envs/tf_env/lib/python3.8/site-packages/" --no-dependencies --force "/Users/lanez/Downloads/tensorflow_macos/arm64/grpcio-1.33.2-cp38-cp38-macosx_11_0_arm64.whl"
   pip install --upgrade -t "/Users/lanez/miniforge3/envs/tf_env/lib/python3.8/site-packages/" --no-dependencies --force "/Users/lanez/Downloads/tensorflow_macos/arm64/h5py-2.10.0-cp38-cp38-macosx_11_0_arm64.whl"
   pip install --upgrade -t "/Users/lanez/miniforge3/envs/tf_env/lib/python3.8/site-packages/" --no-dependencies --force "/Users/lanez/Downloads/tensorflow_macos/arm64/tensorflow_addons-0.11.2+mlcompute-cp38-cp38-macosx_11_0_arm64.whl"

   conda install -c conda-forge -y absl-py
   conda install -c conda-forge -y astunparse
   conda install -c conda-forge -y gast
   conda install -c conda-forge -y opt_einsum
   conda install -c conda-forge -y termcolor
   conda install -c conda-forge -y typing_extensions
   conda install -c conda-forge -y wheel
   conda install -c conda-forge -y typeguard

   pip install tensorboard
   pip install wrapt flatbuffers tensorflow_estimator google_pasta keras_preprocessing protobuf

   pip install --upgrade -t "/Users/lanez/miniforge3/envs/tf_env/lib/python3.8/site-packages/" --no-dependencies --force "/Users/lanez/Downloads/tensorflow_macos/arm64/tensorflow_macos-0.1a1-cp38-cp38-macosx_11_0_arm64.whl"
   ```
4. check version in python:
   ```
   import tensorflow as tf
   tf.__version__
   ```
