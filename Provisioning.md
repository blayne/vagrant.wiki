Vagrant can run provisioning shells scripts upon a `vagrant up`.

1) Place a shell script in the Vagrant directory  
2) Add a provision line to the Vagrantfile (Eg. `config.vm.provision :shell, path: "bootstrap.sh"`)

## Example

Shell Script
```
#!/usr/bin/env bash

apt-get update
apt-get install -y apache2
if ! [ -L /var/www ]; then
  rm -rf /var/www
  ln -fs /vagrant /var/www
fi
```

### Vagrantfile Config Line
```
Vagrant.configure("2") do |config|
  config.vm.box = "hashicorp/precise32"
  config.vm.provision :shell, path: "bootstrap.sh"
end
```

## Resources

http://stackoverflow.com/questions/16647069/should-i-use-vagrant-or-docker-io-for-creating-an-isolated-environment