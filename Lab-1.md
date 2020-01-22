In this first lab, we used an online VM software type thing called "vSphere" in order to open up a firewall program known as "OpnSense". We connected the firewall to a WAN and a LAN, but we had to switch where the WAN and LAN were connected in order to get them to work. 

We had to go through a lot of settings, many of which weren't actually explained to us. Eventually, we reached the point where we used OpnSense to ping champlain.edu. Following this, we issued commands into Windows Powershell through another VM set up on vsphere, such as 'whoami', 'hostname', 'ping', and 'ipconfig'. 

Once all this was done, we accessed champlain.edu using the VM, confirming everything we did worked. Then we did a trace route (tracert) on champlain.edu, showing the route that is taken by the VM to access champlain.edu

Finally, we made sure we'd be able to access VMs remotely using "viewportal.champlain.edu". We used this website to remotely access vsphere, which makes sure that we'll be able to access it remotely in the future.

Terms to go over:
1. DHCP
2. em0/em1
3. RFC1918