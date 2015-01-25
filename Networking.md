# Port Forwarding

```
# Add the following line to the Vagrant file
config.vm.network :forwarded_port, host: 4567, guest: 80
```