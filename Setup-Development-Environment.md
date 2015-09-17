The development environment is provided in a virtual machine, which will include all the software you need and runs in virtual box. You need to install virtual box - a virtualizer software, which allows you to run another operating system inside a host operating system giving you the illusion that you have another computer.

Vagrant is a program that helps setup the virtual machine for development, so you need to install vagrant too.

Follow the following steps to setup your environment:

0. Download the Vagrant file http://downloads.sil.org/vagrant/Vagrantfile and re-download it if it has been updated.
0. Run `vagrant up` to start the virtual machine. This command will follow the Vargrantfile file to download the virtual machine (base box) if it hasn't done so and invoke scripts to setup software on the virtual machine.
0. Run `vagrant halt` to stop the virtual machine.
0. Run `vagrant provision` when you are asked to. This command will update the configuration of the virtual machine. 