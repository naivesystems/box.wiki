### Create a Linode

Choose a Distribution: AlmaLinux 9 or Fedora 38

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

Once it's up, you should see something like

```
HO: Using hostname nsbox.local instead of nsbox.local
2023/11/07 22:55:09 http://127.0.0.1:8081/a/projects/
2023/11/07 22:55:14 http://127.0.0.1:8081/a/projects/
...
```

To try it without a domain name and SSL certificates, you can temporarily add an entry to your `/etc/hosts` file (or `C:\Windows\System32\Drivers\etc\hosts` on Windows).

```
# add a line to your hosts file, where 11.22.33.44 must be replaced by the actual IP address of your machine
11.22.33.44 nsbox.local
```

Then you need to open up a few ports in the firewall. Run as root:

```
# firewall-cmd --add-port=8080/tcp
# firewall-cmd --add-port=8443/tcp
# firewall-cmd --add-port=9440-9444/tcp
# firewall-cmd --add-port=9992/tcp
# firewall-cmd --add-port=29418/tcp
```

Now you can open the following links:

* Redmine: https://nsbox.local:9441
* Gerrit: https://nsbox.local:9442
* Buildbot: https://nsbox.local:9443
* Mailpit: https://nsbox.local:9444

Default username/password is admin/admin.

To make the firewall rules permanent:

```
# firewall-cmd --runtime-to-permanent
```

### Run as a service

TODO