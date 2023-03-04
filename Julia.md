# Getting start with Julia

Julia is a high-level, dynamic programming language designed specifically to meet the computational demands of numerical and scientific computing. By using Julia with Anaconda, you can create reproducible and efficient workflows that enable you to perform complex data analysis and computations with ease.

This documentation will take you through the step-by-step process of installing Julia on both your local computer and virtual machine, as well as of configuring Julia with Anaconda environments to optimize the workflow.

## Installing Julia in your machine
To install Julia in your machine follow these steps:
1. Check out the last stable version at the [official website](https://julialang.org/downloads/), e.g. `Julia 1.8.1`, the in your home directory download the official pre-compiled binary:
```sh
wget https://julialang-s3.julialang.org/bin/linux/x64/1.8/julia-1.8.1-linux-x86_64.tar.gz
```
2. Complete the installation, extracting the downloaded archive:
```sh
tar zxvf julia-1.8.1-linux-x86_64.tar.gz
```
3. To make Julia executable with `julia`, add the full path of Julia’s bin directory to the `PATH` environment variable in `~/.bashrc`:
```sh
nano ~/.bashrc
```
4. Add the following line to the file:
```bash
export PATH="$PATH:~/julia-1.8.1/bin"
```
5. Make Julia executable loading the modified `~/.bashrc`:
```sh
source ~/.bashrc
```
6. Start your `Julia` session simply with
```sh
julia
```
If in the future you update Julia, remember to modify also `~/.bashrc`! Finally, you can safely delete the file `julia-1.8.1-linux-x86_64.tar.gz`

## Using Julia in Jupyter Notebooks
To add the Julia kernel on Jupyter, start a  `Julia` session on terminal and install the `IJulia` package:
```julia
using Pkg; Pkg.add("IJulia")
```
