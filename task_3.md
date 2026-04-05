# Task 3

## Firewall and Network Security

### Changing SSH Port
1. Open sshd_config:

```bash
sudo vim /etc/ssh/sshd_config
```

Added this line:
```
Port 2222
```

2. Restarting SSH:

```bash
sudo systemctl restart sshd
```

3. Verified SSH is listening on 2222:

```bash
sudo systemctl status sshd
```

Output:
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
     Active: active (running) since Fri 2026-04-03 06:26:47 UTC; 4min 40s ago
   Main PID: 1888 (sshd)
     CGroup: /system.slice/ssh.service
             └─1888 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
Apr 03 06:26:47 eko sshd[1888]: Server listening on 0.0.0.0 port 2222.
Apr 03 06:26:47 eko sshd[1888]: Server listening on :: port 2222.
```

4. Adding port 2222 to Azure:
   - Went to the inbound port rules in the networking part
   - Added inbound port rules:
     - Destination port: `2222`
     - Protocol: `TCP`
     - Action: `Allow`
     - Priority: `310`
     - Name: `allow_ssh_2222`

5. Test SSH connection on new port (from local machine):
```bash
ssh -i eko_key.pem -p 2222 eko_071@20.41.105.200
```

> Actually ran into an issue here where I wasted a lot of time. I wasn't able to do this over hostel WiFi, but when I switched to my mobile data, it worked perfectly.

### UFW Configuration

1. Set default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

2. Allow required ports:

```bash
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

3. Enable logging:

```bash
sudo ufw logging on
```

4. Enable UFW:

```bash
sudo ufw enable
```

5. Verify UFW status:

```bash
sudo ufw status verbose
```

Output:
```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
2222/tcp                   ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
2222/tcp (v6)              ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
```

6. Add HTTP and HTTPS to Azure as well:
   - Port `80`, Priority `320`, Name `allow_http`
   - Port `443`, Priority `330`, Name `allow_https`

### Verifying UFW Logs
Check UFW logs are being written:
```bash
sudo tail -f /var/log/ufw.log
```

This showed a lot of stuff which looked like logs.