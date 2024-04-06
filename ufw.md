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

**check status and rules:**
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
```
sudo ufw allow 3306/tcp
```

**deleting rules**
> by rule number
```
sudo ufw status numbered
```
```
sudo ufw delete 2
```
> by actual rule
```
sudo ufw delete allow http
```
```
sudo ufw delete allow 80
```

**other commands:**
```
sudo ufw disable
```
```
sudo ufw reset
```
```
sudo ufw reload
```

