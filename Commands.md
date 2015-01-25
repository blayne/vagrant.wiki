`vagrant init <box>`: initializes a Vagrantfile for a box  
`vagrant box add <box_name> <url>`: adds a Vagrant 'box' (machine image) to the Vagrant setup  (Eg. `vagrant box add hashicorp/precise32 http://files.vagrantup.com/precise32.box`)
`vagrant up`: using the Vagrantfile in the current directory, bring the image up  
`vagrant ssh`: ssh into the cwd vagrant image  
`vagrant destroy`: destroy the vagrant image