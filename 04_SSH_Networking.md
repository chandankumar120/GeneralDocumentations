# SSH & Networking

## Generate SSH Key

```bash
ssh-keygen -t ed25519
```

## Configure SSH

```bash
mkdir -p ~/.ssh
touch ~/.ssh/config
chmod 600 ~/.ssh/config
```

Example:

```text
Host prod
    HostName server.example.com
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```

## Test GitHub

```bash
ssh -T git@github.com
```

## Tailscale

Start:

```bash
tailscale up
```

Status:

```bash
tailscale status
```

## Network Commands

```bash
ping google.com
lsof -i
netstat -an
```