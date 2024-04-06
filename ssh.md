**Create user:**
1. useradd -m -d /home/rub3n rub3n -s /bin/bash
2. passwd rub3n
3. echo 'rub3n ALL=(ALL) ALL' >> /etc/sudoers

**List users:**
- cat /etc/passwd

**Delete user:**
- userdel -r user_name

**Allow login ssh with user and password:**
1. sudo nano /etc/ssh/sshd_config
2. PasswordAuthentication yes
3. sudo systemctl restart ssh