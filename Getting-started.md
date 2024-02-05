# Virtual Machines
Virtual Machines (VMs) are remote virtual environments that simulate the hardware and resources of a physical computer. You can connect to a VM and run code remotely, via SSH, 24/7. CloudVeneto, which hosts the physical remote servers, can give you some (very) limited resources to create VMs inside your own project, to which you have exclusive access. However, at this time, CloudVeneto cores are extremely slow, and the only benefit would be RAM availability.

Thus, before creating a new virtual machine, consider using one of the shared virtual machines of the LIPh Lab:
| Name | IP Address | Flavor |
|-----------------|-----------------|-----------------|
| LIPh_ECO | 10.64.37.228 | 32cores 80GB 25GB |
| LIPh_NEURO | 10.64.37.193 | 32cores 80GB 25GB |
| LIPh_GENES | 10.64.37.103 | 32cores 48GB 25GB |
| LIPh_Small | 10.64.37.40 | 32cores 48GB 25GB |

These VMs are hosted in the project *FIS03Teorici*, built upon newer hardware. Multiple members of the group can access these machines, so keep in mind that the computational time will be sometimes shared. A step-by-step guide to accessing and using these LIPh machines can be found [here](./LIPh-machines---step-by-step).

## Accessing VMs via SSH
VMs in CloudVeneto can be accessed through SSH. Keep in mind that, usually, you cannot access virtual machines directly, but you need to go through a gate connection (`gate.cloudveneto.it`), for which you need an INFN account.

On Linux and Mac OS, in your home folder, you should have a hidden `.ssh` folder with a `config` file inside. Inside this config file, you can create "hosts" to which you will connect through SSH. For instance, you can create a host to connect to the CloudVeneto gate in the following way:
```sh
Host gate_cloudveneto
  HostName gate.cloudveneto.it
  User your_user_name
```
and then you will be able to connect to the gate by typing `ssh gate` in your terminal.

To avoid entering passwords and to connect to virtual machines in CloudVeneto, you will need a *key pair*. An SSH keypair is a set of two keys that are used to authenticate a user and establish a secure encrypted connection over the SSH protocol. The two keys are known as the public key and the private key. The public key is shared with the server that the user wants to connect to, while the private key is kept secure on the user's local machine, i.e. your computer. 

Key pairs can be generated in different ways, including from the CloudVeneto Dashboard. If you want to generate your own key pair, you can type the following command in a terminal
```bash
ssh-keygen -t rsa -b 2048 -v
```
Once you enter the file name, e.g. `my_key`, and leave the passphrase empty, two files will be created. The `.pub` file is a public alphanumeric string, whereas the other file is your private key. Usually, the `.pem` extension is added to the private key. This keypair can be used to access directly to VMs. In your VM, inside the `.ssh` folder of your user there will be an `authorized_keys` file that contains the public keys. If you add the alphanumeric string contained in the `.pub` file, you will be able to connect to the machine with your private key through the command
```sh
scp -i /path/to/private_key.pem your_user_name_on_the_VM@your_VM_IP
```
where `your_VM_IP` is the IP address of the machine, `your_user_name_on_the_VM` is the username, and you need to specify the path to your `.pem` file. Keypairs can also be created from the CloudVeneto dashboard. The public alphanumeric string will be displayed in the dashboard, and the private key will be downloaded at the moment of creation. It is advised to put the keypair inside the hidden `.ssh` folder. Then, you need to make the key private using the command
```bash
chmod 600 private_key.pem
```

Keep in mind that CloudVeneto VMs do not have public IPs, so you need to access them through the gate - i.e., the IPs are only visible once you login into the gate. If you have the gate host configured, you can do this by adding to the `config` file the following host:
```sh
Host your_VM
  HostName your_VM_IP
  User your_user_name_on_the_VM
  IdentityFile /path/to/private_key.pem
  ProxyJump gate_cloudveneto
```
Then, your VM can be accessed directly through the gate with the command `ssh your_VM`.

***
## Creating a (slow) VM
If you want your own project and your own VMs, you should [register in CloudVeneto](https://cloudveneto.ict.unipd.it/dashboard/auth/login/?next=/dashboard/). Once your project is set up (it may take a few days), you will have a given number of virtual CPUs (vCPUs) and RAM space to host your VMs. To create a virtual machine, refer to the [official documentation](https://userguide.cloudveneto.it/en/latest/AdminVMs-nocontext.html#creating-virtual-machines). Honest suggestion: use this only if you can run your simulations for weeks, as at the moment the cores are very slow :)

The important, not-to-be-missed steps are the following:
1. Create a private SSH key, e.g. `your_KEY.pem`, from the CloudVeneto dashboard. 
2. Download the key and move it into the folder `.ssh` of your computer.
3. Change the permission of your key:
```bash
chmod 600 your_KEY.pem.pem
```
4. Create the virtual machine using the dashboard. You will be able to select the vCPU and RAM by choosing a "flavour". Once you choose an OS by selecting a "source" (at the time of writing, Ubuntu-bionic-2022-11-03 is recommended) and your key, your VM will be initialized with your keypair associated to the user `ubuntu`.
5. You will be able to access the VM via SSH as explained above. Enjoy!
  
***
## Creating and Attaching Volumes
CloudVeneto flavours usually have limited disk space (e.g., 25GB) for the OS and software. All your code and data should be stored in an appropriately created volume, that is independent on the VM and needs to be attached to it.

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
4. Assign a label to the volume, e.g. `DATA`:
```bash
sudo e2label /dev/vdb DATA
```
5. As a good practice, create a folder named `attached_volume` in `mnt`
```bash
cd ../../mnt
sudo mkdir attached_volume
```
6. __Each time you reboot your machine__, mount the volume:
```bash
sudo mount LABEL=DATA /mnt/attached_volume
```
For the `ECO` machine the label is `ECODATA`. 
If you don't remember the label, you can search for attached volumes by 
```bash
grep vdb /proc/partitions
```
Then, if it is attached, it will show up and you can mount it using
```bash
sudo mount /dev/vdb /mnt/attached_volume
```
7. Claim ownership of the folder, if needed:
```bash
sudo chown -R $USER /mnt/attached_volume
```
***