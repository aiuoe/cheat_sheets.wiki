**create user:**
```
useradd -m -d /home/devops devops -s /bin/bash
```
```
passwd devops
```
```
echo 'devops ALL=(ALL) ALL' >> /etc/sudoers
```
---
**list users:**
```
cat /etc/passwd
```
---
**delete user:**
```
userdel -r user_name
```
---
**allow login ssh with user and password:**
```
sudo nano /etc/ssh/sshd_config
```
>uncomment: `#PasswordAuthentication yes`
```
sudo systemctl restart ssh
```