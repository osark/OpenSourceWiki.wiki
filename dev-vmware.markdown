# Setup
Dev server has `vmware` software to run _Virtual Machines_.
There are currently two virtual machines:  
* Win12SQL
* win7-Photoshop

All Virtual Machines are located at `/home/Vm's/`. Each VM has two `vmnet` network interfaces to access both sub-networks.

# Auto-start
It was requested that both VM's be available after booting the server. This was achieved using `/etc/rc.local` script.

A version of the _rc_ script can be found on this wiki project files as `rc.local` on project root.
