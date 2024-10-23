### Preparation

Suppose you have bought a domain name and set it up with Cloudflare.

### Create a Tunnel

Create a Cloudflare tunnel and install Cloudflare on the machine for deployment following [the official guide](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/#1-create-a-tunnel).

### Add Public Hostnames

In the **Public Hostnames** tab, choose a **Domain** and specify the 7 subdomains:

```
login
portal
bug
build
review
mail
x
```

Specify the service as `https://127.0.0.1`.

Under **Additional application settings**, turn on **No TLS Verify**:

![image](https://github.com/user-attachments/assets/e961f860-f88b-451f-b947-b19d0ca915e8)

Select **Save tunnel**.

Note: When you create a tunnel, you can only add one public hostname. You can configure the created tunnel and add more public hostnames in the **Public Hostnames** tab.

After you add all domains, it will be like:

![image](https://github.com/user-attachments/assets/6b01f4d3-8e3c-47e2-88c5-8e04b449fb39)

### Run with your domain

[Modify ip_unprivileged_port_start](https://github.com/naivesystems/box/wiki/AlmaLinux-or-Fedora-or-RHEL/_edit#modify-ip_unprivileged_port_start) 

Follow the instructions in [AlmaLinux or Fedora or RHEL](https://github.com/naivesystems/box/wiki/AlmaLinux-or-Fedora-or-RHEL) and set the domain, subdomains and port when you run `nsbox`:
```
 ./portal --workdir $PWD/workdir/ \
--hostname nsbox.app \
--login_domain login.nsbox.app \
--portal_domain portal.nsbox.app \
--bug_domain bug.nsbox.app \
--build_domain build.nsbox.app \
--review_domain review.nsbox.app \
--mail_domain mail.nsbox.app \
--cross_domain x.nsbox.app \
--port 443
```


