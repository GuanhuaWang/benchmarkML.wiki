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





