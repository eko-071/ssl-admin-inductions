# Task 1

## Creating an Ubuntu VM in Azure

- VM name: eko
- Region chosen: Korea Central
- Image: ubuntu 22.04
- Size: Standard B2ats v2 (2 vcpus, 1 GiB memory)
- Username: eko_071
- Public IP: 20.41.105.200

1. Set `eko_key.pem` as read-only
```bash
chmod 400 eko_key.pem
```

2. SSH into the VM
```bash
ssh -i eko_key.pem eko_071@20.41.105.200
```

## System Updates and Security

1. Updating system packages:
```bash
sudo apt update
sudo apt upgrade
```

2. Setting up unattended upgrades:
```bash
sudo apt install unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

This should be the content of the file.
```                                              
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

And when you run:
```bash
systemctl status unattended-upgrades
```
This should be the output:
```
● unattended-upgrades.service - Unattended Upgrades Shutdown
     Loaded: loaded (/lib/systemd/system/unattended-upgrades.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2026-03-10 15:03:59 UTC; 1h 46min ago
       Docs: man:unattended-upgrade(8)
   Main PID: 818 (unattended-upgr)
      Tasks: 2 (limit: 1004)
     Memory: 8.3M
        CPU: 67ms
     CGroup: /system.slice/unattended-upgrades.service
             └─818 /usr/bin/python3 /usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal

Mar 10 15:03:59 eko systemd[1]: Started Unattended Upgrades Shutdown.
```
