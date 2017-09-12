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
***
https://developer.nvidia.com/cuda-downloads
***








