# Installing Anaconda

To install Anaconda on your virtual machine, follow these steps:
1. From the home directory, navigate to the temporary files folder by running
```lua
cd /tmp
```
```bash
cd /tmp
```
```console
cd /tmp
```
2. Download the latest version of [Anaconda](https://www.anaconda.com/products/distribution), e.g. `Anaconda3-2022.10-Linux-x86_64`, by running:
```bash
wget https://repo.anaconda.com/archive/Anaconda3-2022.10-Linux-x86_64.sh
```
3. Install Anaconda by running:
```lua
bash Anaconda3-2022.10-Linux-x86_64.sh
```

***
# Setting up environments
Once Anaconda is installed, a virtual environment `base` will be automatically loaded. For mostly everyday use, you don't need to create other environments. However, follow these steps, if you want to create isolated environments that have their own set of packages and dependencies, enabling you to switch between different projects without worrying about conflicts between packages.

```lua
conda create --name myenv python=3.8
```
***
# Installing Julia

Install Julia on your environment in Anaconda by running:
```bash
conda install -c conda-forge julia
```

To use Julia with Jupyter Notebook, install the IJulia package:
```bash
julia
```
```julia
using Pkg; Pkg.add(“IJulia”)
```