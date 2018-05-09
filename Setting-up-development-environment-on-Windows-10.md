1. Download and install the latest versions of the following software.
   - [Git client](https://git-scm.com/download/win) - tested with 2.16.2
   - [VirtualBox](https://www.virtualbox.org/wiki/Downloads) - tested with 5.2.8
   - [Vagrant](https://www.vagrantup.com/downloads.html) - tested with 2.1.1
0. Add **user** environment variable named ``HOME`` with value ``%USERPROFILE%``. To do it paste this into git bash:
   ```sh
   setx HOME "%USERPROFILE%"
   ```
0. Restart git bash.
0. If you are behind a proxy there are some extra steps you need to do:
   1. Copy and paste the code below this into git bash. Do not forget to replace ``<username>``, ``<password>``, ``<proxy>`` and ``<port>`` with actual values. Also make sure that ``<password>`` is URL encoded if it contains URL reserved characters [see RFC3986](https://tools.ietf.org/html/rfc3986#page-11). You can encode your password online at [www.urlencoder.org](https://www.urlencoder.org/):
      ```sh
      cat > $HOME/.bash_profile << EOF
      umask 0002
      export ALL_PROXY=http://<username>:<password>@<proxy>:<port>/
      export NO_PROXY=127.0.0.1,10.,192.168.,.local,localhost`[ -n "$USERDNSDOMAIN" ] && echo ",.${USERDNSDOMAIN,,}"`
      export HTTP_PROXY=\$ALL_PROXY
      export HTTPS_PROXY=\$ALL_PROXY
      export FTP_PROXY=\$ALL_PROXY
      export no_proxy=\$NO_PROXY
      export http_proxy=\$ALL_PROXY
      export https_proxy=\$ALL_PROXY
      export ftp_proxy=\$ALL_PROXY
      EOF
      ```
   0. If you are planning to use ssh to clone this repository, you should also paste this:
      ```sh
      cat > $HOME/.ssh/config << EOF
      Host github.com
        ProxyCommand connect -h %h %p
        Hostname ssh.github.com
        Port 443
      EOF
      ```
0. Restart git bash.
0. Inside git bash copy paste:
   ```sh
   vagrant plugin install vagrant-proxyconf vagrant-timezone vagrant-vbguest
   ```
0. I would recommend downloading and replacing your global GIT configuration file (``$HOME/.gitconfig``) with this [.gitconfig](//raw.githubusercontent.com/auriusbendikas/development-environment/master/ansible-roles/git/templates/.gitconfig.j2). Just replace  {{ git_user }} and {{ git_mail }} with your user name and email respectfully. Or you can just copy `[core]` section of the file to your existing config file. Without this ansible installation scripts might fail on Windows environments due to line ending mismatch.
0. Clone this repository.
0. If you have your public ssh key located at ``$HOME/.ssh/id_rsa.pub``, it will be automatically copied to the development environment.

# Starting Vagrant for the first time
1. Choose your development machine by opening git bash console and navigating to development environment machine folder. It resides inside "machines" folder in "development-environment" GIT project.
0. To start vagrant type:
   ```sh
   vagrant up
   ```
0. Wait for installation to complete it might take up to an hour depending on CPU and internet speed. You can monitor progress in the git bash console.
0. If you have encountered any errors, please check the [[troubleshooting]] section.
0. Restart vagrant box by typing:
   ```sh
   vagrant reload
   ```
0. After everything is done you can login with following credentials.
   ```
   Username: vagrant
   Password: vagrant
   ```
>For more vagrant commands look at [[vagrant command line cheat sheet]]