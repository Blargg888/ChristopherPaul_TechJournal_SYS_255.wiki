Page that I used to help me do this:
[Here](https://mediatemple.net/community/products/dv/204643810/how-do-i-disable-ssh-login-for-the-root-user)

Use "Insert" key to edit.

Use "esc" key to finish editing

Type ":exit" and hit return to exit editor.

**How I did it:**

First, enter this file using a text editor "/etc/ssh/sshd_config"

Example: "vi /etc/ssh/sshd_config"

In the /etc/ssh/sshd_config file, I found and edited a line that read "#PermitRootLogin yes" to say "#PermitRootLogin no"



**How to check the user id of a user:**

"id -u (username)"

**How to check information of all users:**

"cat /etc/passwd"

**How to exit the vi editor**

(Note: information taken from [Howtogeek.com](www.howtogeek.com))

"First, press the Esc key a few times. This will ensure vi is out of Insert mode and in Command mode.
    
Second, type :q! and press Enter. This tells vi to quit without saving any changes. (If you do want to save your        changes, type :wq instead.)"

**Restart sshd to activate changes**

Command example:

[root@root ~]# /etc/init.d/sshd restart

Stopping sshd: [ OK ]

Starting sshd: [ OK ]

[root@root ~]#