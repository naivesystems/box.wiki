### Create a Linode

Choose a Distribution: AlmaLinux 9

Linode Plan: Shared CPU -> Linode 8 GB

ssh into the Linode as root to continue.

### Disable SELinux

```
# setenforce 0
# sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
```

### Install dependencies

```
# dnf install -y git podman tar
```

### Create an unprivileged user

```
# useradd -m -s /bin/bash nsbox
# mkdir /home/nsbox/.ssh
# cp /root/.ssh/authorized_keys /home/nsbox/.ssh/
# chmod 700 /home/nsbox/.ssh
# chown -R nsbox:nsbox /home/nsbox/.ssh
```

Log out and ssh again as the `nsbox` user. All operations below are executed as the `nsbox` user.

### Download the binary

```
$ cd ~
$ curl -L https://github.com/naivesystems/box/releases/download/v0.1.2/nsbox-linux-amd64 --output nsbox
$ chmod +x nsbox
$ ./nsbox --help
```

### First run

```
$ mkdir workdir
$ ./nsbox -workdir $PWD/workdir
```

### Run as a service

TODO