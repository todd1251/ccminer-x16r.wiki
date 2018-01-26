Linux build instructions (Ubuntu 16.08):

Install CUDA 9.0 first.

```
sudo apt-get update && sudo apt-get install --no-install-recommends -y build-essential linux-headers-generic ca-certificates curl wget libssl-dev libcurl4-openssl-dev git make automake libgomp1 libcurl3
git clone https://github.com/todd1251/ccminer-x16r.git ccminer
cd ccminer
PATH=$PATH:/usr/local/cuda/bin ./build.sh 
```