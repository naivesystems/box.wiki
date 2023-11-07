### Create a Linode

Choose a Distribution: AlmaLinux 9

Linode Plan: Shared CPU -> Nanode 1 GB

ssh into the Linode as root to continue.

### Disable SELinux

```
# setenforce 0
# sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
```

### Install dependencies

### Create an unprivileged user

```
# useradd -m -s /bin/bash nsbox
# su nsbox
```

All operations below are executed as the `nsbox` user.

### Download the binary

```
$ cd ~
$ curl https://github.com/naivesystems/box/releases/download/v0.1.0/nsbox-linux-amd64 --output nsbox
$ chmod +x nsbox
$ ./nsbox --help
```