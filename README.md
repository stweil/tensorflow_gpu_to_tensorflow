# tensorflow_gpu_to_tensorflow

This Python code provides a dummy package `tensorflow-gpu` for other packages
which require `tensorflow-gpu` but also work with `tensorflow`.

It can be used on hosts without GPU support which require tensorflow 1.15.

It can also be used with NVIDIA Jetson Xavier and Nano.
NVIDIA provides packages named `tensorflow-1.15*` on
https://developer.download.nvidia.com/compute/redist/jp/v44/tensorflow/.
Those packages have GPU support, but provide a `tensorflow` package
instead of the expected `tensorflow-gpu`.

## Installation

Just run

    pip install .
