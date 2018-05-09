# Error occurred during installation of VirtualBox Guest Additions

This happens very often. Sometimes the provisioning continues successfully, sometimes it stops with an error "Vagrant was unable to mount VirtualBox shared folders".

If the provisioning stopped just restart it by typing:
```
vagrant reload --provision
```