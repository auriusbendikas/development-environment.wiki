This project automates creation and provisioning of development environments. It is using [Vagrant](https://www.vagrantup.com/) for managing virtual development environments, [VirtualBox](https://www.virtualbox.org/) as virtualization software, [Ansible](https://www.ansible.com/) for provisioning and [Eclipse](http://www.eclipse.org/) as IDE.

# Project details

* All available vagrant development environments are listed under [machines](../tree/master/machines) folder.
* Each development environment usually consists of a ``Vagrantfile`` and ``environment.yml`` (file name can be customized).
* ``environment.yml`` lists all Ansible roles that will be executed to provision development environment.
* Implementation code for Ansibe roles is located in [ansible-roles](../tree/master/ansible-roles) folder.

# More information

* [[Setting up development environment on Windows 10]]
* [[Installing Eclipse]]
* [[Customizing vagrant development environment]]
* [[Vagrant command line cheat sheet]]