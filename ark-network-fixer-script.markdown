# Challenge

Automatically change all IPs of _ArkDev_ internal servers in our local `/etc/hosts` file according to current machine local network _1/2_.

# Network Fixer Script __ark_network_fixer.sh__

This script checks the current local network, and make sure that you have entries in you `/etc/hosts` that has IPs on the wrong sub-network, and changes these entries automatically.

You can call this script manually. It has an interactive mode that show the changed `/etc/hosts` file, and can take backup files of your `/etc/hosts` files before fixing it.

To run this script manually you have to be _root_ or use `sudo` command.

* Download this file from the wiki project files.
* Change file permissions to executable
* Change Owner to _root_
* Place the file in your `/usr/local/bin` folder

```bash
wget http://dev-server/open-source/opensourcewiki/raw/master/ark_network_fixer.sh
chmod 755 ark_network_fixer.sh
sudo chown root:root ark_network_fixer.sh
sudo mv ark_network_fixer.sh /usr/local/bin
```

# Network Change Dispatcher __99ark_network_fixer__

This simple script is used by _NetworkManager_ to detect any changes in network interfaces and call the __ark_network_fixer.sh__ script.

If you don't have _NetworkManager_ on your system, you can consult your distribution documentation or online help and find where you need to call the __ark_network_fixer.sh__ script.

This file depends on __ark_network_fixer.sh__ and you must follow the previous steps to download and configure __ark_network_fixer.sh__ for this file to work. But __ark_network_fixer.sh__ doesn't need this file to work.

* Download this file from the wiki project files.
* Change file permissions to only executable by owner.
* Change Owner to _root_
* Place the file in `/etc/NetworkManager/dispatcher.d` folder

```bash
wget http://dev-server/open-source/opensourcewiki/raw/master/99ark_network_fixer
chmod 700 99ark_network_fixer
sudo chown root:root 99ark_network_fixer
sudo mv 99ark_network_fixer /etc/NetworkManager/dispatcher.d
```