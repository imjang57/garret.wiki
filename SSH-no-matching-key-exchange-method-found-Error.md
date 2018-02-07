# SSH no matching key exchange method found Error

Error message :

```bash
$ Unable to negotiate with 182.168.0.15 port 22: no matching key exchange method found. Their offer: diffie-hellman-group1-sha1
```

Edit SSH client configuration file `/etc/ssh/ssh_config` :

```
HostkeyAlgorithms ssh-dss,ssh-rsa
KexAlgorithms +diffie-hellman-group1-sha1
```
