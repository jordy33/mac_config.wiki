Setting

In your $HOME/.ssh/config file you can turn on KeepAlive with the following commands:

```
Host *
  ServerAliveInterval 600
```

In the ubuntu server:

Edit the following file:
```
sudo vim /etc/ssh/sshd_config
```

Add at the bottom:
```
ClientAliveInterval 120
```

Restart the ssh server
```
sudo service ssh restart
```