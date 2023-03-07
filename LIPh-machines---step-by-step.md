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
1. Register with INFN.
2. In your computer, enter the hidden `.ssh` folder in your home directory.
3. In the `config` file, add the host
```sh
Host gate_cloudveneto
  HostName gate.cloudveneto.it
  User your_user_name
```
where `your_user_name` is your INFN username.
4. Check that you are able to connect to the gate by running `ssh gate`.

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
Host your_VM
  HostName your_VM_IP
  User your_user_name_on_the_VM
  IdentityFile /path/to/private_key.pem
  ProxyJump gate_cloudveneto
```
where `your_VM_IP` is the IP of the LIPh machine, `your_user_name_on_the_VM` will be your username (in this guide, we will use `efermi`), and `/path/to/private_key.pem` is the path to your private key (e.g., `~/.ssh/private_key.pem`).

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
5. In your own computer, add the host
to the `config` file inside your local `.ssh` folder.
***

## Step 3: setting up personal space

1. Create a folder in the volume, usually in `/mnt/attached_volume`. Please, follow the suggested format, e.g. `data_efermi`:
```bash
sudo mkdir /mnt/attached_volume/data_efermi
```
2. Create a symbolic link by running:
```bash
ln -s /mnt/attached_volume/data_efermi/ ~/data_efermi
```
3. Set your user as owner of your space inside the volume by running:
```bash
sudo chown -R efermi /mnt/attached_volume/data_efermi
```

Remember to attach the volume each time you reboot!
```bash
sudo mount LABEL=NEURODATA /mnt/attached_volume
```

***

## Accessing the Virtual Machine

To access the virtual machine, follow these steps:
1. On your virtual machine, create a `.ssh` folder and create an `authorized_keys` file and manually copy the text of your public key (the one stored in CloudVeneto dashboard).
```bash
mkdir -m 700 .ssh
sudo nano .ssh/authorized_keys
```
2. On your computer, create a 

Create an `authorized_keys` file and manually copy the text of your public key (the one stored in CloudVeneto dashboard).
```bash
sudo nano .ssh/authorized_keys
```
3. On your computer, add a new host to the `.ssh/config` file:
```bash
Host gate_cloudveneto
   HostName gate.cloudveneto.it
   User efermi
   IdentityFile ~/.ssh/key_LIPh.pem
   ForwardX11 no

Host liph_eco
   HostName 10.64.37.X
   User efermi
   IdentityFile ~/.ssh/key_LIPh.pem
   ProxyCommand ssh -W %h:%p gate_cloudveneto
   LocalForward 8080 localhost:8080
```
4. Open a terminal and run the following command, entering CloudVeneto master password when prompted:
```bash
ssh liph_eco
```