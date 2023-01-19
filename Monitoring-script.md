## Explaining the script

Finally, you have to create a simple script called monitoring.sh. It must be developed in bash. At server startup, the script will display some information (listed below) on all terminals every 10 minutes.

```bash
#!/bin/bash
# Bash script

wall "
Operating System: $(. /etc/os-release; echo "$NAME")
Kernel: $(uname -r)
CPU(s): $(nproc)
vCPU(s): $(cat /proc/cpuinfo | grep processor | wc -l)
$(free --mega | grep Mem | awk '{ printf("Memory Usage: %.0f/%.0fMB (%.2f%%)\n", $3, $2, $3/$2 * 100.0) }')
$(df -h . | sed 1d | awk '{ printf("Disk Usage: %.2f/%.2fGb (%.0f%%)\n", $3, $4, $5) }')
$(grep 'cpu ' /proc/stat | awk '{ printf("CPU load: %.2f%%\n", ($2+$4)*100/($2+$4+$5)) }')
$(who -b | awk '{ print("Last reboot: "$3 " " $4) }')
Connections TCP: $(ss -tn src :4242 | grep -i "estab" | wc -l) ESTABLISHED
User log: $(who | wc -l)
Network: IP $(ip addr | grep "inet " | sed 1d | awk '{ print($2) }') ($(ip addr | grep ether | awk '{ print($2) }'))
Sudo: $(cat /var/log/sudo/sudo.log | wc -l | awk '{ print $1/2 }') cmd
$(if grep -q /dev/mapper /etc/fstab
	then
echo "LVM is in use"
	else
echo "LVM not in use"
	fi)
"
```

Let's break down the script i've created.

### Operating System

- `echo "Operating System: $(. /etc/os-release; echo "$NAME")"`

   The /etc/os-release and /usr/lib/os-release files contain operating system identification data. From that data, we're extracting the info of the $NAME variable.

### Kernel

- `echo "Kernel: $(uname -r)"`

   The command uname prints system information. We use the command + the `-r` or `--kernel-release` to print the kernel version.

### CPU(s)

- `echo "CPU(s): $(nproc)"`

   The command nproc prints the number of processing units available.

### vCPU(s)

- `echo "vCPU(s): $(cat /proc/cpuinfo | grep processor | wc -l)"`

   The /proc/cpuinfo file stores CPU and system architecture dependent items. From that, we grep any available vCPU. First cpu will start with 0.

### Memory Usage (as percentage)

- `free --mega | grep Mem | awk '{ printf("Memory Usage: %.0f/%.0fMB (%.2f%%)\n", $3, $2, $3/$2 * 100.0) }'`

   The free command displays the amount of free and used memory in the system. We use the --mega flag to display the amount of memory in MB.

### Disk Usage

- `df -h . | sed 1d | awk '{ printf("Disk Usage: %.2f/%.2fGb (%.0f%%)\n", $3, $4, $5) }'`

   The `df` command reports the file system disk space usage, using the option `-h` to print sizes in powers of 1000 and specifying the file `.`. Then we use the command `sed 1d` to delete the first line of the output of the first command and use the data to display the info about the disk usage.

### CPU Load

   We start by using the command `grep 'cpu' /proc/stat` to

### Last Reboot

- `who -b | awk '{ print("Last reboot: "$3 " " $4) }'`
   The command `who` will print information about users who are currently logged in, while the option `-b` will print the time of the last system boot.

### TCP Connections

- `echo "TCP Connections: $(ss -tn src :4242 | grep -i "estab" | wc -l) ESTABLISHED"`

## Creating a cron job

Each user, including root, can have a cron file. These files don't exist by default, but can be created using the `crontab -e` command that's also used to edit a cron file.

In the cron file, we will add the following lines:

```bash
   */10 * * * * /usr/local/bin/monitoring.sh
   @reboot sleep 20 && /usr/local/bin/monitoring.sh
```

The first line is the cron job that will execute every ten minutes (you can check out [this](https://crontab.guru/#*/10_*_*_*) link to better understand the cron syntax).
The second line is to execute the script 20 seconds after starting the server.


