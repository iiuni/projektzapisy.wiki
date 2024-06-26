Wstęp TODO  
(Na Ubuntu i Windowsie działa out of the box)

## Odblokowanie portu

### iptables
```bash
# iptables -A INPUT -p tcp --dport 8000 -s 192.168.x.x -j ACCEPT
```

### uwf
```bash
# ufw allow from 192.168.x.x proto tcp to any port 8000
```
## Łączenie się z maszyną
TODO  
Można używać hostname.