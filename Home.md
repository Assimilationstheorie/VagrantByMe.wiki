Welcome to the VagrantByMe-Wiki!

### Facts:
* PHP: 7.2.16
* mySQL: 5.7.25
* VirtualBox: 6.0.x
* Vagrant: 2.2.6

### Installation:
* Install [VirtualBox 6.0.x](https://www.virtualbox.org/) - [Older Builds](https://www.virtualbox.org/wiki/Download_Old_Builds_6_0)
* Install [Vagrant 2.2.6](https://www.vagrantup.com/) - [Older Builds](https://releases.hashicorp.com/vagrant)
* Install Vagrant-Plugin [VBguest](https://github.com/dotless-de/vagrant-vbguest)
`vagrant plugin install vagrant-vbguest`
* Install Vagrant-Plugin [Hostmanager](https://github.com/devopsgroup-io/vagrant-hostmanager)
`vagrant plugin install vagrant-hostmanager`

### Usage:
* Put the "Vagrantfile" and "bootstrap" in your project
* Modify `config.vm.hostname` [Vagrantfile - #73]
* Run `vagrant up` and wait
* Open your modified hostname in Browser [Default: [http://vagrantbyme.local/](http://vagrantbyme.local/)]

### Database:
* Open MODIFIEDHOSTNAME.local/phpmyadmin in Browser [Default: [http://vagrantbyme.local/phpmyadmin/](http://vagrantbyme.local/phpmyadmin/)]
* Username and passwort is `root` [Change it in the bootstrap-file - #4]!