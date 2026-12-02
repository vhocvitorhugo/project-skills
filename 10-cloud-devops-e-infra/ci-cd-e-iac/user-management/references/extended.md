# Conteúdo modularizado


## PAM Configuration

The settings below are fragments for the named configuration files, not shell commands or a complete PAM stack. Use distro-supported profile tooling, preserve recovery access and validate authentication in a separate session. Do not append faillock lines without the required ordering/control flow.

```text
# PAM config files are in /etc/pam.d/
# Each file controls auth for a specific service (sshd, login, sudo, etc.)

# Enforce password complexity via pam_pwquality
# /etc/pam.d/common-password (Debian) or /etc/pam.d/system-auth (RHEL)
password requisite pam_pwquality.so retry=3 minlen=12 dcredit=-1 ucredit=-1 ocredit=-1 lcredit=-1

# Configure /etc/security/pwquality.conf
minlen = 12
dcredit = -1
ucredit = -1
ocredit = -1
lcredit = -1
maxrepeat = 3
dictcheck = 1

# Limit concurrent logins per user
# /etc/security/limits.conf
jsmith hard maxlogins 3
@developers hard maxlogins 5

# Lock account after 5 failed login attempts
# /etc/pam.d/common-auth (Debian)
auth required pam_faillock.so preauth silent deny=5 unlock_time=900
auth required pam_faillock.so authfail deny=5 unlock_time=900

# View failed login attempts
faillock --user jsmith

# Unlock a locked account
faillock --user jsmith --reset
```

## LDAP / Active Directory Integration

```bash
# Install SSSD and realmd for AD integration (Ubuntu/Debian)
apt install -y sssd realmd adcli sssd-tools libnss-sss libpam-sss

# Install SSSD and realmd (RHEL/CentOS)
dnf install -y sssd realmd adcli sssd-tools oddjob oddjob-mkhomedir

# Discover and join an Active Directory domain
realm discover corp.example.com
realm join corp.example.com -U admin@CORP.EXAMPLE.COM

# Verify the join
realm list

# Allow specific AD groups to log in
realm permit -g "Linux Admins@corp.example.com"
realm permit -g "Developers@corp.example.com"

# Deny all except permitted groups
realm deny --all
realm permit -g "Linux Admins@corp.example.com"

# Restart SSSD after config changes
systemctl restart sssd

# Test LDAP user lookup
id jsmith
getent passwd jsmith

# Grant sudo to an AD group
echo '%linux\ admins ALL=(ALL) ALL' > /etc/sudoers.d/ad-admins
```

## Bulk User Management Scripts

### Bulk User Creation from CSV

Illustrative simple CSV only: reject headers/empty rows, option-like usernames, unapproved groups and shells before running. Use a proper CSV parser for quoting/commas. Add fail-fast handling and stop on any useradd/chpasswd/chage failure; never continue as if provisioned. Docker group/CLI access and broad sudo are effectively privileged, not restricted application access. Do not grant these examples without explicit role authorization.

```bash
#!/bin/bash
set -euo pipefail
# bulk-create-users.sh
# CSV format: username,fullname,groups,shell
# Example: jsmith,Jane Smith,developers;docker,/bin/bash

CSV_FILE="${1:?Usage: $0 <users.csv>}"

while IFS=',' read -r username fullname groups shell; do
  # Skip header line
  [[ "$username" == "username" ]] && continue

  if id "$username" &>/dev/null; then
    echo "SKIP: User $username already exists"
    continue
  fi

  # Replace semicolons with commas for -G flag
  group_list="${groups//;/,}"

  useradd -m -s "$shell" -c "$fullname" -G "$group_list" "$username"
  # Generate a random temporary password
  temp_pass=$(openssl rand -base64 12)
  echo "$username:$temp_pass" | chpasswd
  chage -d 0 "$username"   # Force password change at first login

  # Deliver the temporary secret only through an approved private channel.
  # Never print it to terminal logs, CI output or the report.
  unset temp_pass
  echo "CREATED: $username (groups: $group_list)"
done < "$CSV_FILE"
```

### Quick Access Audit Commands

```bash
# List non-system users (UID >= 1000)
awk -F: '$3 >= 1000 && $3 < 65534 { printf "%-20s UID=%-6s Shell=%s\n", $1, $3, $7 }' /etc/passwd

# List users with sudo access
getent group sudo wheel 2>/dev/null

# Find accounts that have never logged in
lastlog | awk '$0 ~ /Never logged in/ { print $1 }'

# Find empty password fields; ! indicates a locked field, not an empty password.
awk -F: '$2 == "" { print $1 }' /etc/shadow 2>/dev/null
```

## Troubleshooting

| Symptom | Diagnostic Command | Common Fix |
|---|---|---|
| User cannot log in | `passwd -S username`, `faillock --user username` | Unlock account, reset password, check shell |
| "not in sudoers" error | `sudo -l -U username` | Add user to sudo group or create sudoers.d file |
| Group membership not applied | `id username`, `groups username` | User must log out and back in for new groups |
| LDAP/AD user not found | `id aduser`, `sssctl user-show aduser` | Check SSSD status, clear cache: `sss_cache -E` |
| Permission denied on file | `ls -la file`, `getfacl file` | Fix ownership/permissions, check SELinux context |
| PAM lockout after failed attempts | `faillock --user username` | `faillock --user username --reset` |
| Home directory not created | Check `/etc/login.defs` CREATEHOME | Use `useradd -m` or enable `pam_mkhomedir` |
| Password policy not enforced | Check `/etc/pam.d/common-password` | Install and configure `pam_pwquality` |

## Related Skills

- `linux-administration` -- General Linux server management
- `ssh-configuration` -- SSH key-based authentication for managed users
- `systemd-services` -- Service accounts and systemd user instances
- `performance-tuning` -- Resource limits per user via cgroups and ulimits

## Limitations

- Infrastructure commands can disrupt services: confirm target host/scope and have backups/snapshots before mutating state.
- Docs-only import: upstream scripts and templates not bundled.

