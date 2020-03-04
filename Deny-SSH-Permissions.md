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