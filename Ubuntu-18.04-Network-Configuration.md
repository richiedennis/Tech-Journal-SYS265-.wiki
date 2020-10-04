This is a tutorial for setting up a Static IP on Ubuntu 18.0
* CD into the /etc/netplan directory. This is where the file is that we need to edit to configure the IP. Do an ls command and you should see a file named something like, "50-cloud-init.yaml."
* Use a text editor to open the file (my preferred choice is vi) and you should see something like this:
> network:
> > version: 2
> > renderer: networkd
> > ethernets:
> > > ens192
> > > > dhcp4: yes

* You will want to edit the file to look similar the example below (change the addresses to suit your network):

