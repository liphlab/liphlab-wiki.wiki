Anaconda and Miniconda are both popular distribution platforms for Python, and they both use the Conda package manager, which simplifies the installation and management of packages and dependencies.

Anaconda is a full-featured distribution platform that comes with a comprehensive set of pre-installed packages, as well as a user-friendly graphical interface for managing packages and creating virtual environments.

Miniconda, on the other hand, is a minimal version of Anaconda that includes only the basic components needed to run Python and the Conda package manager. It allows users to install only the packages they need, making it a more lightweight and customizable option than Anaconda.

We thus recommend to prefer the installation of Miniconda.

# Installing Anaconda or Miniconda

Due to space limitation, we strongly suggest to install Anaconda or Miniconda on your volume (e.g. on `data_efermi`).
To install Anaconda or Miniconda on your virtual machine, follow these steps:

1. From the home directory, move to your volume navigate to the temporary files folder by running
```sh
cd /data_efermi
```

2. Download the latest version of [Anaconda](https://www.anaconda.com/products/distribution), e.g. `Anaconda3-2022.10-Linux-x86_64`, or [Miniconda](https://www.repo.anaconda.com/miniconda) by running:
```sh
wget https://repo.anaconda.com/archive/Anaconda3-2022.10-Linux-x86_64.sh
```
3. Install Anaconda or Miniconda by running:
```sh
bash Anaconda3-2022.10-Linux-x86_64.sh
```

4. At the end of the installation, it will ask for the installation path, e.g. `~/data_efermi/Anaconda3`.

***
# Setting up environments
Once Anaconda is installed, a virtual environment `base` will be automatically loaded. For mostly everyday use, you don't need to create other environments. 
Though, it is sometimes useful to create isolated environments that have their own set of packages and dependencies, enabling you to switch between different projects without worrying about conflicts between packages. Here are some basic commands to manage your virtual environments:
1. Create a virtual environment `myenv`. You may specify some specific version of your language (e.g. `python 3.8`):
```sh
conda create --name myenv python=3.8
```
2. Once the environment is created, activate it using the following command:
```sh
conda activate myenv
```
3. From now on, each library installed will be installed *only* in `myenv`. For instance the following command will install `pandas` only in the environment:
```sh
conda install pandas
```
4. You can deactivate the environment using the following command:
```sh
conda deactivate
```

## Running Jupyter Notebooks on the Virtual Machine with tmux
To run Jupyter Notebooks on your virtual machine with the interface on your computer, follow these steps:
1. Open a `tmux` (or a `screen`) session on your virtual machine:
```sh
tmux new
```
2. Start a Jupyter session without the browser interface and with the port specified in your `.ssh/config`, e.g., `8080`:
```sh
jupyter notebook --no-browser --port=8080 
```
3. Follow the instructions on the screen, i.e., copy and paste to your browser:
```sh
http://127.0.0.1:8080/?token=f927ab1add97477d122443f55bc61ebaba57ba09566d620cd
```
Now the notebook will last open until you kill the session, even when you disconnect your computer from CloudVeneto. 
Some useful commands for `tmux` are listed [here](https://www.redhat.com/sysadmin/introduction-tmux-linux).

