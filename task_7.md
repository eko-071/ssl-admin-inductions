# Task 7

## VPN Configuration

### Installing WireGuard

1. Install WireGuard:

```bash
sudo apt install wireguard
```

### Generating Keys

1. Generate server keys:

```bash
sudo wg genkey | sudo tee /etc/wireguard/server_private.key | wg pubkey | sudo tee /etc/wireguard/server_public.key
sudo chmod 600 /etc/wireguard/server_private.key
```

2. Generate client keys:

```bash
sudo wg genkey | sudo tee /etc/wireguard/client1_private.key | wg pubkey | sudo tee /etc/wireguard/client1_public.key
sudo chmod 600 /etc/wireguard/client1_private.key

sudo wg genkey | sudo tee /etc/wireguard/client2_private.key | wg pubkey | sudo tee /etc/wireguard/client2_public.key
sudo chmod 600 /etc/wireguard/client2_private.key
```

### Server Configuration

1. Create server config:

```bash
sudo vim /etc/wireguard/wg0.conf
```

Added these stuff:

```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = iH0F9rOxVBRVqARvO1CPhHbpMgfGjMZGa5fnmdnp92Q=
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
# Client 1
PublicKey = Rz4iUAItjS0mTOKoIf6M8Bii2Xo46y/0HI+bNRqEi1A=
AllowedIPs = 10.0.0.2/32

[Peer]
# Client 2
PublicKey = 71OTbcCvenxWyL2hJTwyKhaIWWM8H0n049Hw/XuDAVM=
AllowedIPs = 10.0.0.3/32
```

2. Lock down the config:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

### Enable IP Forwarding

1. Opened sysctl.conf:

```bash
sudo vim /etc/sysctl.conf
```

I found and uncommented this line:
```
net.ipv4.ip_forward=1
```

2. Applied it:

```bash
sudo sysctl -p
```

Output:
```
net.ipv4.ip_forward = 1
```

### Firewall Configuration

1. Allow WireGuard through UFW:

```bash
sudo ufw allow 51820/udp
```

2. Add port `51820` to Azure NSG:
   - Port: `51820`
   - Protocol: `UDP`
   - Priority: `340`
   - Name: `allow-wireguard`

### Starting WireGuard

1. Start and enable WireGuard:

```bash
sudo systemctl enable --now wg-quick@wg0
```

2. Verify it's running:

```bash
sudo systemctl status wg-quick@wg0
sudo wg show
```

Output from `systemctl status`:
```
● wg-quick@wg0.service - WireGuard via wg-quick(8) for wg0
     Loaded: loaded (/lib/systemd/system/wg-quick@.service; enabled; vendor preset:>
     Active: active (exited) since Fri 2026-04-03 11:04:59 UTC; 22min ago
       Docs: man:wg-quick(8)
             man:wg(8)
             https://www.wireguard.com/
             https://www.wireguard.com/quickstart/
             https://git.zx2c4.com/wireguard-tools/about/src/man/wg-quick.8
             https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8
    Process: 3379 ExecStart=/usr/bin/wg-quick up wg0 (code=exited, status=0/SUCCESS)
   Main PID: 3379 (code=exited, status=0/SUCCESS)
        CPU: 45ms
```

Output from `wg show`:
```
interface: wg0
  public key: 52DU2u+rf8tc54QiqTlHIZkbGLuej58JpjCWtAuqXE0=
  private key: (hidden)
  listening port: 51820
peer: Rz4iUAItjS0mTOKoIf6M8Bii2Xo46y/0HI+bNRqEi1A=
  allowed ips: 10.0.0.2/32
peer: 71OTbcCvenxWyL2hJTwyKhaIWWM8H0n049Hw/XuDAVM=
  allowed ips: 10.0.0.3/32
```

### Client Configuration Files

1. Create client 1 config:

```bash
sudo vim /etc/wireguard/client1.conf
```

```ini
[Interface]
Address = 10.0.0.2/24
PrivateKey = cK4d6hPg5uJQ2Xrrijyejq11l053TpcRjISINm/5OWw=
DNS = 8.8.8.8

[Peer]
PublicKey = 52DU2u+rf8tc54QiqTlHIZkbGLuej58JpjCWtAuqXE0=
Endpoint = 20.41.105.200:51820
AllowedIPs = 0.0.0.0/0
```

2. Create client 2 config:

```bash
sudo vim /etc/wireguard/client2.conf
```

```ini
[Interface]
Address = 10.0.0.3/24
PrivateKey = yC6or9n0m3P73U5Y4Q6nfKrii1h/sUvkr8f8VVOX6ls=
DNS = 8.8.8.8

[Peer]
PublicKey = 52DU2u+rf8tc54QiqTlHIZkbGLuej58JpjCWtAuqXE0=
Endpoint = 20.41.105.200:51820
AllowedIPs = 0.0.0.0/0
```

## Keys

`server_private.key` = iH0F9rOxVBRVqARvO1CPhHbpMgfGjMZGa5fnmdnp92Q=
`server_public.key` = 52DU2u+rf8tc54QiqTlHIZkbGLuej58JpjCWtAuqXE0=
`client1_public.key` = Rz4iUAItjS0mTOKoIf6M8Bii2Xo46y/0HI+bNRqEi1A=
`client1_private.key` = cK4d6hPg5uJQ2Xrrijyejq11l053TpcRjISINm/5OWw=
`client2_public.key` = 71OTbcCvenxWyL2hJTwyKhaIWWM8H0n049Hw/XuDAVM=
`client2_private.key` = yC6or9n0m3P73U5Y4Q6nfKrii1h/sUvkr8f8VVOX6ls=