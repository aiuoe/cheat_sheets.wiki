
---

# SSH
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
**list users:**
```
cat /etc/passwd
```
**delete user:**
```
userdel -r user_name
```
**allow login ssh with user and password:**
```
sudo nano /etc/ssh/sshd_config
```
>uncomment: `#PasswordAuthentication yes`
```
sudo systemctl restart ssh
```

---

# UFW
**install:**
```
sudo apt install ufw
```

**setting up default policies:**
```
sudo ufw default deny incoming
```
```
sudo ufw default allow outgoing
```

**allow ssh connections:**
```
sudo ufw allow ssh
```

**enabling ufw:**
```
sudo ufw enable
```

**see rules:**
```
sudo ufw status verbose
```

**denying connections:**
```
sudo ufw deny http
```

**other allows:**
```
sudo ufw allow http
```
```
sudo ufw allow https
```