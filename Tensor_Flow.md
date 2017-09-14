# Single Node Ubuntu GPU installation
I use g2.2xlarge instance on AWS.

## Install CUDA 8
simply running

`lspci | grep -i nvidia`

It shows we are using GPU named NVIDIA Corporation GK104GL [GRID K520] (rev a1).

Get all the updates

`sudo apt-get update`

Install gcc

`sudo apt install gcc`

Find the corresponding CUDA lib.

https://developer.nvidia.com/cuda-downloads

And then find the ubuntu 16.04 cuda8

`wget https://developer.nvidia.com/compute/cuda/8.0/Prod2/local_installers/cuda_8.0.61_375.26_linux-run`

After that

`sudo sh cuda_8.0.61_375.26_linux.run`


## Use Tensorflow Estimator

Make sure you upgrade TF from 1.2.0 to 1.3.0

`pip install --upgrade tensorflow==1.3.0`

## Python overhead for GEMM

GEneral Matrix to Matrix Multiplication is important in deep learning

### Python Matrix Multiplication shifting (NumPy)

To do efficient numerical computing in Python, we typically use libraries like NumPy that do expensive operations such as matrix multiplication outside Python, using highly efficient code implemented in another language. Unfortunately, there can still be a lot of overhead from switching back to Python every operation. This overhead is especially bad if you want to run computations on GPUs or in a distributed manner, where there can be a high cost to transferring data

### TensorFlow lifting all computation outside Python

TensorFlow also does its heavy lifting outside Python, but it takes things a step further to avoid this overhead. Instead of running a single expensive operation independently from Python, TensorFlow lets us describe a graph of interacting operations that run entirely outside Python. This approach is similar to that used in Theano or Torch



