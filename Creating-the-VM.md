### Choosing the OS

Since I'm new to system administration, I've chosen Debian because it's more user-friendly and because it has a vast amount of packages in its default repository.

### Machine settings

- Download the LTS of the [debian ISO](https://www.debian.org/download)
- Click in `New` to create a new VM
- Choose the name of your vm
- In the `Machine Folder` section, select the `/nfs/sgoinfre/<your_user>` directory
- In `Type` select `Linux`
- In `Version` select `Debian` 

After creating the VM, go to the VM `Settings`, to `Network` and change the field `Attached to:` to `Bridge adapter`.

### Creating the partitions

To complete the mandatory part, you must create at least 2 encrypted partitions using LVM. I’ve chosen to create the partitions structure of the bonus part. The structure is as shown below:

![partitions bonus](https://raw.githubusercontent.com/angelamcosta/born2beroot/main/src/partitions%20structure.png)
    
I've created the partitions using the following configs:
    
    500M - Primary - Beginning - Ext2 - /boot
    
    max - Logical - physical volume for encryption
    
    - Configure the encrypted volumes
        - Choose encryption password (save it, you should take notes of all the passwords you are creating)
    - Configure the Logical Volume Manager
        - Create volume group
        - Choose a name for your vg
        - Select the encrypted partition
        - Create the logical volumes
        - Format the logical volumes accordingly