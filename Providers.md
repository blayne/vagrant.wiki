To set a provider, issue the `vagrant up` command with the provider flag once.

Eg. `vagrant up --provider=vmware_fusion`

## Digital Ocean

To use Digital Ocean as a provider:  
https://github.com/smdahlen/vagrant-digitalocean

***Useful Vagrantfile attributes for DigitalOcean***
```
    provider.ssh_key_name = 'blayne'
    override.ssh.username = 'blayne'
    config.vm.hostname='vagrant'
```