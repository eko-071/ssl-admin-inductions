# Task 2

> Note: I did task 3 before this task.

## Enhanced SSH Security

### SSH Configuration

1. Open sshd_config:

```bash
sudo vim /etc/ssh/sshd_config
```

Added the following lines after Port 2222:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

2. Restarted SSH:

```bash
sudo systemctl restart sshd
```

3. Verify the configuration has no errors:

```bash
sudo sshd -t
```

There was no output, which meant no errors.

### fail2ban Configuration

1. Install fail2ban:

```bash
sudo apt install fail2ban
```

2. Create local config file:

```bash
sudo nano /etc/fail2ban/jail.local
```

Add the following:
```
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 5

[sshd]
enabled = true
port = 2222
```

- **bantime** — how long an IP is banned after too many failures (1 hour)
- **findtime** — the window in which failures are counted (10 minutes)
- **maxretry** — number of failures before a ban (5 attempts)

3. Start and enable fail2ban:

```bash
sudo systemctl enable --now fail2ban
```

4. Verify fail2ban is running:

```bash
sudo systemctl status fail2ban
```

Expected output:
```
● fail2ban.service - Fail2Ban Service
     Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled; vendor preset: enabled)
     Active: active (running) since Fri 2026-04-03 07:09:01 UTC
   Main PID: 2795 (fail2ban-server)
Apr 03 07:09:01 eko systemd[1]: Started Fail2Ban Service.
Apr 03 07:09:01 eko fail2ban-server[2795]: Server ready
```

5. Verified fail2ban is watching SSH:

```bash
sudo fail2ban-client status sshd
```

Expected output:
```
Status for the jail: sshd
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	0
|  `- File list:	/var/log/auth.log
`- Actions
   |- Currently banned:	0
   |- Total banned:	0
   `- Banned IP list:
```