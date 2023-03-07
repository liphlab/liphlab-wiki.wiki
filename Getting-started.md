## Creating a Virtual Machine
Before creating a new virtual machine, consider to use one of the following virtual machines of the LIPh Lab:
| Name | IP Address | Flavor |
|-----------------|-----------------|-----------------|
| LIPh_ECO | 10.64.37.228 | 32cores 80GB 25GB |
| LIPh_NEURO | 10.64.37.193 | 32cores 80GB 25GB |
| LIPh_GENES | 10.64.37.103 | 32cores 48GB 25GB |
| LIPh_Small | 10.64.37.40 | 32cores 48GB 25GB |


To create a virtual machine, refer to the [official documentation](https://userguide.cloudveneto.it/en/latest/AdminVMs-nocontext.html#creating-virtual-machines), or follow these steps:
1. Create a private key, e.g. `key_LIPH`, from the CloudVeneto dashboard.
2. Download the key and move it into the folder `.ssh` of your computer.
3. Change the permission of your key:
```bash
chmod 600 key_LIPH.pem
```
4. Create the virtual machine using the dashboard, adding details (e.g. flavor) and selecting the key.
  
***

## Creating and Attaching Volumes

To create and attach volumes, refer to the [official documentation](https://userguide.cloudveneto.it/en/latest/ManagingStorage.html#create-a-volume), or follow these steps:
1. Create a volume from CloudVeneto dashboard and attach it to the machine.
2. On the virtual machine, locate the volume:
```bash
grep vdb /proc/partitions
```
3. __Only the first time__, format the volume:
```bash
sudo mkfs -t ext4 /dev/vdb
```
4. Assign a label to the volume, e.g. `NEURODATA`:
```bash
sudo e2label /dev/vdb NEURODATA
```
5. As a good practice, create a folder named `attached_volume` in `mnt`
```bash
cd ../../mnt
sudo mkdir attached_volume
```
6. __Each time you reboot your machine__, mount the volume:
```bash
sudo mount LABEL=NEURODATA /mnt/attached_volume
```


***

## Creating Users

To create a user, e.g. `efermi`, run these commands on the virtual machine:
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
su - efermi
```

***

## Setting up Personal Space on Volume

To set up personal space on the volume, follow these steps:

1. Create a folder in the volume. Please, follow the suggested format, e.g. `data_efermi`.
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