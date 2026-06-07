# MacBook M5 - System Setup

## Security

- Enable Find My Mac
- Configure Touch ID
- Configure Screen Lock Timeout
- Enable Automatic Updates

---

## Install Xcode Command Line Tools

```bash
xcode-select --install
```

---

## Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify:

```bash
brew --version
brew update
brew upgrade
```

---

# User & Group Management

## Current User Information

```bash
whoami
id
groups
```

---

## List Local Users

```bash
dscl . list /Users
```

Human users only:

```bash
dscl . list /Users UniqueID | awk '$2 >= 500 {print $1}'
```

---

## View User Details

```bash
id username
dscl . read /Users/username
```

---

## List Groups

```bash
dscl . list /Groups
```

---

## View Group Details

```bash
dscl . read /Groups/admin
```

Check members:

```bash
dseditgroup -o read admin
```

---

## Create Group

```bash
sudo dseditgroup -o create developers
```

Verify:

```bash
dscl . list /Groups | grep developers
```

---

## Delete Group

```bash
sudo dseditgroup -o delete developers
```

---

## Add User To Group

Example:

```bash
sudo dseditgroup -o edit -a username -t user developers
```

Verify:

```bash
id username
```

---

## Remove User From Group

```bash
sudo dseditgroup -o edit -d username -t user developers
```

---

## Add User To Admin Group

```bash
sudo dseditgroup -o edit -a username -t user admin
```

Verify:

```bash
dseditgroup -o checkmember -m username admin
```

---

## Remove Admin Access

```bash
sudo dseditgroup -o edit -d username -t user admin
```

---

## Common Groups

| Group | Purpose |
|---------|----------|
| admin | Administrative access |
| staff | Default user group |
| wheel | System administration |
| everyone | All users |

---

# Sudo Configuration

## Check Current Sudo Access

```bash
sudo -l
```

---

## Edit Sudoers Safely

Always use:

```bash
sudo visudo
```

Never edit:

```text
/etc/sudoers
```

directly with a text editor.

---

## Grant Full Sudo Access To User

Inside sudoers:

```text
username ALL=(ALL) ALL
```

---

## Passwordless Sudo

Inside sudoers:

```text
username ALL=(ALL) NOPASSWD: ALL
```

---

## Allow Specific Commands Only

Example:

```text
username ALL=(ALL) /usr/bin/systemsetup
```

Example:

```text
username ALL=(ALL) /opt/homebrew/bin/brew
```

---

## Create Custom Sudo Rules

Preferred approach:

Create file:

```bash
sudo mkdir -p /etc/sudoers.d
sudo visudo -f /etc/sudoers.d/developers
```

Example:

```text
%developers ALL=(ALL) ALL
```

Passwordless:

```text
%developers ALL=(ALL) NOPASSWD: ALL
```

---

## Validate Sudo Configuration

```bash
sudo visudo -c
```

Validate included files:

```bash
sudo visudo -c -f /etc/sudoers.d/developers
```

---

## Lock User Account

```bash
sudo pwpolicy -u username -setpolicy "isDisabled=1"
```

---

## Unlock User Account

```bash
sudo pwpolicy -u username -clearaccountpolicies
```

---

## Important System Files

```text
~/.zshrc
~/.zprofile
~/.gitconfig
~/.ssh/config
/etc/hosts
/etc/sudoers
/etc/sudoers.d/
/var/log/
```

---

## Useful Verification Commands

Current user:

```bash
whoami
```

Groups:

```bash
groups
```

Admin members:

```bash
dseditgroup -o read admin
```

Check sudo:

```bash
sudo -l
```

Validate sudoers:

```bash
sudo visudo -c
```