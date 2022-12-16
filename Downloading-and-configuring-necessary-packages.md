## Downloading and configuring necessary packages

After unlocking the disk, login with the user created during installation and then use the command `su -` to login as root. You will need a few packages (download only what you will use). I chose to download the following:

#### Sudo

```
    apt-get install sudo
```

To configure the sudo command. We can use the command `sudo visudo` to access the sudo config file. We will add the following lines:

-   Authentication using sudo has to be limited to 3 attempts in the event of an incorrect password.

```
    Defaults    passwd_tries=3
```

Note: *This is the default option, but we will make it explicit.*

-   A custom message of your choice has to be displayed if an error due to a wrong password occurs when using sudo.

```
    Defaults    badpass_message="<you error message>"
```

-   Each action using sudo has to be archived, both inputs and outputs. The log file has to be saved in the /var/log/sudo/ folder.


```
    Defaults    logfile=/var/log/sudo/<name of your file>.log
    Defaults    log_input, log_output
```

**NOTE: You will have to create the sudo folder and the log file manually!**

Go to /var/log folder

```
    cd /var/log
```

Then create the folder

```
    sudo mkdir sudo
```

Finally, create the log file

```
    sudo touch <name_of_your_file>.log
```

-   The TTY mode has to be enabled for security reasons.

```
    Defaults    requiretty
```

-   For security reasons too, the paths that can be used by sudo must be restricted.

```
    Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

Also in the sudoers file, add your user under the ```# User privilege specification```

```
    <your_username>    ALL=(ALL:ALL) ALL
```

#### Openssh

```
    apt-get install openssh-server
```

**NOTE: you don't have to install this if you already did during the Debian installation.**

To configure the ssh port and permissions. As per subject instructions, an SSH service will be running on port 4242 only. For security reasons, it must not be possible to connect using SSH as root. We will alter in the /etc/ssh/sshd_config file the lines `#Port 22` to `Port 4242` and `#PermitRootLogin prohibit-password` to `PermitRootLogin no` (both *without* the hashtag). Finally, can use the commands `sudo service ssh restart` and `sudo service ssh status` to check if everything is working accordingly.

#### UFW

```
    apt-get install ufw
```

To configure firewall permissions. We can use `ufw status` to check if the service is active (initially it will be inactive). Then, we can use `ufw allow 4242` to allow connections using the 4242 port. Finally, we can use the commands `ufw enable` and `ufw status` to check if the service is active and the ports are correct.

#### libpam-pwquality

```
    apt-get install libpam-pwquality
```

To set up a strong password policy we will alter in the /etc/pam.d/common-password file the following line:

```
    password    requisite       pam_quality.so  retry=3 difok=7 minlen=10 dcredit=-1 ucredit=-1 lcredit=-1 maxrepeat=3 enforce_for_root reject_username
```

We will also alter the following lines in the /etc/login.defs file

```
    PASS_MAX_DAYS   30
    PASS_MIN_DAYS   2
```

After creating the password rules, you have to enforce them to the already created users. To do that, use the command `sudo nano /etc/shadow` and edit the lines for `root` and `<your_user>`.

At the end of line, you will have something like `:0:99999:7:::`. Those are the PASS_MIN_DAYS, PASS_MAX_DAYS and the PASS_WARN_AGE. You will have to change those lines to `:2:30:7:::`.

#### net-tools

To find out our ip, we can also install the net-tools package by using the command:

```
   apt-get install net-tools
```

And then, use the command `ip a` to get the current ip address.

**NOTE:** search for the `inet <ip>` line.