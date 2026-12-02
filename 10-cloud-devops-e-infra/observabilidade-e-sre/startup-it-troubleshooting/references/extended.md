# Conteúdo modularizado

---

## Email / Calendar Issues

### Google Workspace

```bash
gam user jane@company.com show forwarding    # check rogue forwarding rules
gam user jane@company.com delete forwarding  # remove forwarding
gam user jane@company.com show delegates     # check email delegation
gam user jane@company.com show filters       # check mail filters
```

### Microsoft 365

```powershell
Install-Module ExchangeOnlineManagement -Force -Scope CurrentUser
Connect-ExchangeOnline -UserPrincipalName admin@company.com
Get-MessageTrace -SenderAddress jane@company.com -StartDate (Get-Date).AddDays(-7) -EndDate (Get-Date)
Get-MailboxStatistics -Identity jane@company.com | Select DisplayName,TotalItemSize
```

### Email Deliverability

```bash
dig TXT company.com | grep "v=spf1"             # SPF
dig TXT google._domainkey.company.com            # DKIM
dig TXT _dmarc.company.com                       # DMARC
```

---

## Onboarding Checklist

```bash
# Provision only the approved joiner, role, start date and groups through the IdP.
# Use secure credential bootstrap; no shared welcome password or token in CLI flags.
# Send invitations only to the verified corporate identity and approved teams.
# Discover supported GAM/1Password/Slack/Tailscale commands for the installed versions;
# use SSO/secure secret injection instead of literal admin tokens/auth keys.
```

### First-Day Setup Script (macOS)

Give new hires a reviewed, versioned setup procedure. Download installers only from official sources, verify their release identity and inspect them before authorized execution. Inspect the exact hosted Brewfile and package sources before installation. Preserve existing Git settings; configure identity only as requested. Enable FileVault only after recovery-key escrow is verified; never claim escrow succeeded from a comment.

## Offboarding Checklist

Apply the approved offboarding plan at the authorized time, after confirming identity, holds/retention and transfer scope. Suspension, session revocation, data transfer and mailbox delegation are separate actions; do not grant a manager blanket mailbox access automatically.

```bash
gam update user departed@company.com suspended on             # 1. block all access
gam user departed@company.com signout                         # 2. kill sessions
gam user departed@company.com transfer drive manager@company.com  # 3. transfer Drive
gam user departed@company.com add delegate manager@company.com    # 4. delegate email 30d
curl -X POST "https://slack.com/api/admin.users.remove" \
  -H "Authorization: Bearer xoxp-your-admin-token" \
  -d "user_id=U01DEPARTED&team_id=T01YOURTEAM"               # 5. remove Slack
gh api orgs/your-company/members/departed-username -X DELETE   # 6. remove GitHub
op user suspend departed@company.com                           # 7. revoke 1Password
aws iam delete-login-profile --user-name departed              # 8. revoke AWS console
aws iam list-access-keys --user-name departed                  #    then delete each key
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) Offboarded departed@company.com" >> ~/offboarding-log.txt
```

---

## Video Conferencing

```bash
# macOS
lsof | grep "AppleCamera\|VDC"          # check what owns the camera
pkill -f zoom.us && open -a zoom.us      # restart Zoom
tccutil reset Camera                     # reset camera permissions

# Linux
pactl list short sources                 # list mics
pactl set-source-mute @DEFAULT_SOURCE@ 0 # unmute mic
```

```powershell
Get-CimInstance Win32_SoundDevice | Select Name, Status
```

**Quick fixes:** No audio = check OS mute + correct device. No video = close other conferencing apps. Echo = use headphones. Choppy = need 3+ Mbps upload.

---

## Printer / Peripheral Issues

```bash
# macOS
lpstat -p -d && cancel -a                                    # list printers, clear queue
sudo launchctl stop org.cups.cupsd && sudo launchctl start org.cups.cupsd
system_profiler SPUSBDataType            # USB devices

# Linux
sudo systemctl restart cups              # restart print system
lsusb && dmesg | tail -20               # USB diagnostics
```

```powershell
Restart-Service Spooler -Force                              # restart print spooler
Get-PrintJob -PrinterName "OfficePrinter" | Remove-PrintJob # clear stuck jobs
```

---

## Security Basics

### Endpoint Protection

```bash
# macOS
spctl --status                           # Gatekeeper
csrutil status                           # SIP
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on

# Linux
# Before firewall changes, verify the actual remote-management path and recovery console.
sudo ufw status verbose  # do not blindly enable default-deny over a remote session.
```

```powershell
Get-MpComputerStatus | Select AntivirusEnabled, RealTimeProtectionEnabled
Start-MpScan -ScanType QuickScan
Get-NetFirewallProfile | Select Name, Enabled
```

### Phishing Response

```bash
# Reset credentials through the approved secure workflow; do not put passwords in argv.
gam user compromised@company.com signout             # kill sessions
# Recover/reset compromised factors under the verified incident procedure; retain MFA enforcement.
gam user compromised@company.com show tokens         # check rogue OAuth apps
gam user compromised@company.com show forwarding     # check attacker persistence
```

### Lost / Stolen Device Protocol

1. **Immediately** -- Confirm device identity and approved containment: lock/revoke sessions; assess evidence preservation and backup before authorizing irreversible remote wipe.
2. **Within 15 min** -- Reset password and kill sessions (SSO commands above).
3. **Within 1 hour** -- Revoke and rotate affected credentials at their issuer. `gh auth refresh` is not token revocation/rotation; inventory dependent services before key replacement.
4. **Within 24 hours** -- Review access logs for suspicious activity.

## Related Skills

- incident-management (`incident-management`) -- Structured incident handling
- runbook-creation (`runbook-creation`) -- Documentation standards

## Limitations

- Infrastructure commands can disrupt services: confirm target host/scope and have backups/snapshots before mutating state.
- Docs-only import: upstream scripts and templates not bundled.

