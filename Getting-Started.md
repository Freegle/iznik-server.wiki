= Downloading the VM =

The VM is in OVF format, and can be downloaded from [https://www.ilovefreegle.org/FreegleTest.zip here]. You'll need about 2.24GB of free disk space for the VM.

It is created from and runs under VM Player, which you can get from [https://www.vmware.com/products/workstation.html here].  Apologies if this isn't your virtualisation method of choice, or you'd prefer something like Docker.  Be the change :-)

= Configuring the VM =

# Open the VMware Player
# Select the OVF you extracted from the download earlier
# Import the VM (Virtual Machine)
# Select the VM you imported (Default "FreegleTest") and click "Play virtual machine".
## If you encounter the error ''"Not enough physical memory is available to power on this virtual machine with its configured settings."'' then you probably only need to close the VM player and start it again.
# Log in to the VM using username '''root''' and password '''freegle'''
# '''ifconfig''' to find the IP address of your VM (shown to the right of "inet addr")

On your computer (not in the VM):
# Check that you can reach the VM from your host computer - if not, you might need to change the VM's network settings not to bridge some network interfaces.
## '''ping <VM IP address>''' should show "Reply from <VM IP address>" 4 times.
# Edit your '''hosts''' file on the machine running the VM to point <u>test.ilovefreegle.org</u> at the VM.
## Likely file location: \Windows\System32\drivers\etc\hosts (on the system drive)

In the VM at the command prompt:
# cd /var/www
# sudo rm -r -f iznik
# git clone https://github.com/Freegle/iznik.git
# cd /var/www/iznik/install
# mysql
## CREATE DATABASE iznik;
## GRANT ALL ON *.* TO 'root'@'app2' IDENTIFIED BY 'freegle';
## FLUSH PRIVILEGES;
## use iznik;
## source schema.sql
## QUIT
# hhvm grids.php (this may be slow - took 40 minutes on an Inspiron 1720 with SSD)
# hhvm testenv.php

You should then be able to access:
* The user site, at http://test.ilovefreegle.org  
* PhpMyAdmin, at http://test.ilovefreegle.org:81/phpmyadmin/index.php

= Test Config =

* There is a single test group, centred on Edinburgh.  
* There's a single valid postcode, EH3 6SS, which is in that area.
* There's a test user with an email of test@test.com and a password of freegle.

= Notes / Restrictions =

A few things to note:
* This server is HTTP only, no SSL.  Some of the code (e.g. user profiles) assumes HTTPS and so those won't load.  TODO.
* I've tested that I can log in, and post something to the newsfeed.  That's all so far.  Expect problems.
* I've not tested the ModTools moderation interface in this setup yet.  Please don't use it.
* This is a stripped down version of what's present on the live servers.  Key differences:
** Single server set up.
** No email MTA installed - we don't want to send out mail by mistake.
** No monit to keep components up - if in doubt, reboot.
* The VM is set up **not** to perform automatic package updates.  One reason for this is that we use a custom build of nginx which we don't want overwritten by updates.
