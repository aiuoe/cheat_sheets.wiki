**install:**
```
sudo apt install ufw
```

---
**setting up default policies:**
```
sudo ufw default deny incoming
```
```
sudo ufw default allow outgoing
```

---
**allow ssh connections:**
```
sudo ufw allow ssh
```

---
**enabling ufw:**
```
sudo ufw enable
```

---
**see rules:**
```
sudo ufw status verbose
```

---
**denying connections:**
```
sudo ufw deny http
```

---
**other allows:**
```
sudo ufw allow http
```
```
sudo ufw allow https
```

