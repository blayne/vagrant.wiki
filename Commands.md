`vagrant list-commands`: shows all Vagrant commands

`vagrant <command> -h`: obtain help on any subcommand

`vagrant init <box>`: initializes a Vagrantfile for a box

`vagrant box <command>`: commands associated with manipulating Vagrant boxes

`vagrant box add <box_name> <url>`: adds a Vagrant 'box' (machine image) to the system Vagrant setup  (Eg. `vagrant box add hashicorp/precise32 http://files.vagrantup.com/precise32.box`). After doing so, you must still modify the Vagrantfile `config.vm.box` to include this box. If the add command is not performed, but the box is added to `config.vm.box`, the box will be downloaded automatically.

`vagrant up`: using the Vagrantfile in the current directory, bring the image up

`vagrant ssh`: ssh into the cwd vagrant image

`vagrant suspend`: suspends the VM, writing HDD and RAM to disk

`vagrant halt`: shuts the VM down

`vagrant destroy`: destroy the vagrant image

`vagrant reload`: reloads the Vagrant box. `--provision` may be used to execute the provision line in the Vagrantfile.

`vagrant login`: login to Hashicorp

`vagrant share`: share the Vagrant setup to Hashicorp. To end the share press `CTRL+C`.

`vagrant connect`: connects to a shared Vagrant instance

`vagrant global-status`: lists the state of Vagrant VMs running under the current user

`vagrant package`: packages a currently running VirtualBox environment into a reusable box

`vagrant plugin <arg>`: commands associated with Vagrant plugins

`vagrant provision`: tests the provision lines in the Vagrantfile on a running VM

`vagrant status`: shows the status of the currently running VM