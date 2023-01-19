### Groups and users

#### Your main user

As is stated in the subject, in addition to the root user, a user with your login as username has to be present. This user has to belong to the user42 and sudo groups. We will use the commands `addgroup user42` to create the user42 group, `adduser <your_login> user42` to add your user to it, and `adduser <your_login> sudo` to add your user to the sudo group. You can also check if everything is correct by using the command `getent group <name_of_the_group>` to see if your user is a part of it.

#### Create a new user

The subject states that during the defense, you will have to create a new user and assign it to a group. To create a new user, use the **adduser** command followed by the name of the new user:

```unix
    adduser <your_user>
```
Then, choose a group, and add the new user to it using:

```
    adduser <your_login> <group_name>
```

You can use the user42 group we've created or create a new one.

### Changing the hostname

The subject states that the hostname of your virtual machine must be your login ending with 42 (e.g., wil42). You will have to modify this hostname during your evaluation. To change the hostname, **login as root** using the `su -` command. Then, execute the command:

```
    hostnamectl set-hostname <new_name>
```

After executing the command, type the command `reboot` and press enter. After the reboot, your machine should have the new hostname.

*NOTE*: You should also change the hostname in the files `/etc/hosts` and `/etc/hostname` if they're not already using the new name you've set up.