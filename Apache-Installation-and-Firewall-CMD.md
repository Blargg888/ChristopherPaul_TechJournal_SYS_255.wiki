Use this command to alter the Firewall cmd commands:

firewalld: sudo firewall-cmd --permanent --add-port=80/tcp sudo firewall-cmd --permanent --add-port=443/tcp

Don't forget to ad "--permanent" to add it permanently.

After adding it, use this command to apply it:

sudo firewall-cmd --reload.