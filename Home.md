Welcome to the CloudVeneto-for-dummies wiki!

# Creating a Virtual Machine

To create a virtual machine, refer to the [official documentation](https://userguide.cloudveneto.it/en/latest/AdminVMs-nocontext.html#creating-virtual-machines), or follow these steps:
1. Create a private key, e.g. `key_LIPH`, from the CloudVeneto dashboard.
2. Download the key and move it into the folder `.ssh` of your computer.
3. Change the permission of your key:
```bash
chmod 600 key_LIPH.pem.
```
4. Create the virtual machine using the dashboard, adding details (e.g. flavor) and selecting the key.
  
***

# Creating and Attaching Volumes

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
