**Make directories:**

"mkdir /(directory name)"

**Check all existing directories:**

"ls -l /"

**Change to another user:**

"su - (user name)"

**Create and write to a .txt file:**

"echo (text) > (filename).txt"

**Create and Write to a .txt file in a certain position:**

"echo (text) > (directory path + file name at the end)"

_Example:_

"echo testing > /accounting/Test.txt"

**Add User + Password:**

"useradd (name)"

"passwd (name)"

**Add Group:**

"groupadd (group name)"

**Add group members:**

"usermod -aG (group name) (member name)"

**To add group member and remove them from all other groups:**

"usermod -G (group name) (member name)"

**How to check contents of a file/directory:**

"cat (directory path)"

_Examples:_

"cat /accounting/test.txt"

"cat /home/alice/alice.txt"

**Display a User's File Permissions:**

"ls -ld (name)"

**Display a directory's/group's file permissions:**

"ls -ld /(directory name)/"

**Display a file/directory's file permissions from the file/directory:**

"ls -l" 

(Use this command in the directory you want to see file permissions for)

**Alter rwx file permissions:** (Note: use these commands in the directories you want to be affected.)

_Remove read permissions from others:_ "chmod o-r *"

_Remove write permissions from a group:_ "chmod g-w *"

**Alter what user & group a file/directory belongs to:**

"chown (user name):(group name) (file name)"


**Extra:**

[Visuals on Some Commands](https://docs.google.com/document/d/1MMkDcIrEcfLcHFWO6TgcLlMq-Z2IgOeGmL0SCRW_1-8/edit)

[Video on commands](https://drive.google.com/file/d/1Ik1D2q3U1UK0SnsT51dQCxB-gfklBaPh/view)