# LIPh machines
At the moment, the lab has four machines available.
| Name | IP Address | Flavor |
|-----------------|-----------------|-----------------|
| LIPh_ECO | 10.64.37.228 | 32cores 80GB 25GB |
| LIPh_NEURO | 10.64.37.193 | 32cores 80GB 25GB |
| LIPh_GENES | 10.64.37.103 | 32cores 48GB 25GB |
| LIPh_Small | 10.64.37.40 | 32cores 48GB 25GB |

Depending on what you are working on, you can ask to access them. You will have your own user and a data folder in the attached volume. Please keep in mind that the machines are shared, and so is the disk space. At any time, you need to be in contact with the other people using the VM, to avoid unwanted crashes of your code or a filled hard disk :)

***

## Step 0: setting up the gate connection
As detailed in [here](./Getting-started), CloudVeneto machines can be accessed through an INFN gate. If you are connected to the INFN lan, this step can be skipped, but you will not be able to access the VMs from home or a WiFi connection.
1. Register with INFN, to get a username (e.g. `efermi`) and a password (e.g. `password`).
2. Check that you are able to connect to the gate by running the following and writing your password when prompted:
```sh
   ssh efermi@gate.cloudveneto.it
```
2. In your computer, enter the hidden `.ssh` folder in your home directory.
```sh
   cd .ssh
```
3. To login without password, you can use a keypair (e.g., `gate_key`), which is different from the one you use to connect to your VM described in the next section). Create public and private keys: 
```sh
   ssh-keygen
```
and write `gate_key` as file name in which to save the key.

4. Copy the public key to the gate as follows:
```sh
   ssh-copy-id -i ~/.ssh/gate_key.pub efermi@gate.cloudveneto.it
```
5. In the `config` file, add the host
```sh
Host gate_cloudveneto
   HostName gate.cloudveneto.it
   User efermi
   IdentityFile ~/.ssh/gate_key
   ForwardX11 no
```
where `efermi` is your INFN username. From now on you can access the gate with:
```sh
ssh gate_cloudveneto
```

***

## Step 1: create your key pair
You will access the LIPh machine with your own key pair. As detailed in [here](./Getting-started), an SSH keypair is a set of two keys that are used to authenticate a user and establish a secure encrypted connection over the SSH protocol. The two keys are known as the public key and the private key. The public key is shared with the server that the user wants to connect to, while the private key is kept secure on the user's local machine. 

Open a terminal, move to the `.ssh` folder, and type the following command:
```bash
ssh-keygen -t rsa -b 2048 -v
```
Enter the filename, and leave the passphrase empty. Two files will be created. The `.pub` file is the public alphanumeric string, whereas the other file is your private key. Rename the private key adding the `.pem` extension.

In the config file, add the host
```sh
Host your_VM_name
  HostName your_VM_IP
  User your_user_name_on_the_VM
  IdentityFile /path/to/private_key.pem
  ProxyJump gate_cloudveneto
```
where `your_VM_IP` is the IP of the LIPh machine, `your_user_name_on_the_VM` will be your username (in this guide, we will use `efermi`), and `/path/to/private_key.pem` is the path to your private key (e.g., `~/.ssh/private_key.pem`). Personalize `your_VM_name` as you prefer (e.g., `liph_neuro` or `liph_eco`).

***

## Step 2: setting up the user
You will need to carry out this step together with someone that has already access to the VM. Ask them to login to the VM and, to create your own user (e.g. `efermi`), they will need to run these commands on the virtual machine:
1. Add user:
```bash
sudo adduser efermi
```
2. Make a home directory:
```bash
mkhomedir_helper efermi
```
3. Give root permissions:
```bash
sudo usermod -aG sudo efermi
```
4. Switch to the newly created user and set up the SSH connection:
```bash
su - efermi
mkdir -m 700 ~/.ssh
cd ~/.ssh
sudo nano authorized_keys
```
and copy your public key. Save the `authorized_keys` file.
5. Log out of the VM. In your own computer, check that you can connect to the VM by running `ssh your_VM_name`.

***

## Step 3: setting up personal space
Login to the VM. You will now need to create a data folder in the shared volume.
1. Create a folder in the volume, located `/mnt/attached_volume`. Please, follow the suggested format, e.g. `data_efermi`:
```bash
sudo mkdir /mnt/attached_volume/data_efermi
```
2. Create a symbolic link in your home folder by running:
```bash
ln -s /mnt/attached_volume/data_efermi/ ~/data_efermi
```
3. Set your user as the owner of your space inside the volume by running:
```bash
sudo chown -R efermi /mnt/attached_volume/data_efermi
```
4. Check that you can access the directory by running `cd ~/data_efermi`.

Remember to attach the volume each time you reboot! Otherwise, you will create files in the limited space of the root disk of the VM.
```bash
sudo mount LABEL=DATA /mnt/attached_volume
```
where `DATA` is the label of the partition (e.g. `ECODATA`).
***

## Step 4: enjoy
You will be able to run code in the VM now. Please **always** install Anaconda if you use Python, as explained [here](./Anaconda), to avoid messing up the default installation of the system.

Once you connect with SSH from the terminal, you have a number of options. [Visual Studio Code](Visual-studio) is recommended to manage folders, files, and Github integration. In general, once you close the terminal with which you opened the SSH connection, the process it is running will also stop. To avoid this, you need to use terminal managers such as `tmux` and `screen`, that can be detached and will leave processes running even after you close the SSH connection.

For instance, if you want to run the Python script `~/efermi/data_efermi/script.py`, you can do the following.
1. Open the SSH connection with `ssh your_VM_name`.
2. Create a new terminal with `tmux new-session -s new_terminal`. You will be moved to a new terminal.
3. Run your script `python3 ~/efermi/data_efermi/script.py`
4. Detach from the terminal by pressing `Ctrl + B` and then `D`. You will be moved back to the previous terminal.
5. You can now close the SSH connection. You can always attach to the other terminal by typing `tmux attach -t new_terminal`. You can have as many terminals as you want.
***