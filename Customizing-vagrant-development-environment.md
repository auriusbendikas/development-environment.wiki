Every development environment machine configuration file must be stored in the ``$HOME/.development-environment`` folder. To create configuration folder please paste this into git bash:
```sh
mkdir $HOME/.development-environment
```

Each machine configuration file must be named ``{{machine-name}}.yaml``. Below is an example file for ``aem`` development machine — ``$HOME/.development-environment/aem.yaml``:
```yaml
---
vm_cpus: 4
vm_memory: 8192
vm_macaddress: 1227E07CAE49
git_user: John Doe
git_mail: email@gmail.com
dpi: 192
eclipse_installer_projects:
  - git@github.com:auriusbendikas/eclipse-installer.git
```

# Listing available configuration options 

Some of Ansible roles can be customized and exposes configurations variables inside {{role-name}}/defaults/main.yaml. To list all available customization variables with default values please execute this bash script at the root folder of [ansible-scripts](/auriusbendikas/ansible-scripts) repository:
```sh
find . -type f -path '*/defaults/*.yaml' -printf '\n\033[32m%h/%f:\033[0m\n' -exec cat {} \;
```

# Enabling bridged network adapter

Sometimes it is desired to expose your development environment inside your network. To do that you can enable additional bridged adapter by specifying ``vm_macaddress`` value inside ``{{machine-name}}.yaml`` configuration file. This will redirect all network traffic via this adapter and others will be able to access your environment via IP or Hostname. Example configuration:
```yaml
---

vm_macaddress: 1227E07CAE49
```