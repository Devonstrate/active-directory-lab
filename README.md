# DEFENSE.LAB — Active Directory Home Lab

A self-hosted Active Directory environment built in VirtualBox to practice domain administration, Group Policy hardening, cross-platform domain integration, and basic red team / blue team workflows against a live directory.

## Lab Topology

| VM | Role | Hostname / Name |
|---|---|---|
| Windows Server 2025 (Standard Evaluation) | Domain Controller | `DC01` — forest root `DEFENSE.LAB` |
| Windows 11 | Domain-joined client | `WIN11-CLIENT` |
| Ubuntu | Domain-joined Linux client (SSSD/Kerberos) | `ubuntulabenv` |
| Kali Linux 2026.2 | Attacker / testing box | `kali` |

All four VMs run on an internal VirtualBox network in the `192.168.1.0/24` range, with `DC01` acting as both the domain controller and DNS server (`192.168.1.10`).

---

## 1. Domain Controller Provisioning

Starting from a clean Windows Server 2025 install, the **Active Directory Domain Services** role was added and the server was promoted to stand up a brand-new forest, `DEFENSE.LAB`.

![Initial server hostname](./screenshots/01-initial-server-hostname.png)
*Server Manager on the fresh, unconfigured VM before any roles are added.*

![AD DS role selection](screenshots/02-adds-role-selection.png)
*Add Roles and Features Wizard — selecting **Active Directory Domain Services**.*

![AD DS feature installation](screenshots/03-adds-feature-installation.png)
*Feature installation completes; the server now needs to be promoted to a domain controller.*

![Forest deployment configuration](screenshots/04-forest-deployment-config.png)
*AD DS Configuration Wizard — **Add a new forest**, root domain name `DEFENSE.LAB`.*

![Prerequisites check passed](screenshots/05-prerequisites-check-passed.png)
*Prerequisites check passes (with an expected warning about DNS delegation, since this is a standalone lab forest).*

![DC01 domain joined status](screenshots/06-dc01-domain-joined-status.png)
*Server Manager after promotion — domain is now `DEFENSE.LAB`, hostname `DC01`.*

![ADUC default structure](screenshots/07-aduc-default-structure.png)
*Active Directory Users and Computers, freshly created with the default container structure.*

![ADUC OU hierarchy](screenshots/08-aduc-ou-hierarchy.png)
*Initial custom OU structure under `_DEFENSE_CORP`: **Employees**, **IT_Admins**, **Workstations**.*

---

## 2. Bulk User Provisioning & GPO Baseline

Rather than creating accounts one at a time, employee data was generated as CSV and imported in bulk with PowerShell. A baseline Group Policy Object was also created to enforce password and lockout standards.

![PowerShell CSV user data](screenshots/09-powershell-csv-user-data.png)
*Building `employees.csv` on the DC via a PowerShell here-string (name, username, department, job title).*

![ADUC bulk users provisioned](screenshots/10-aduc-bulk-users-provisioned.png)
*The **Employees** OU now populated with the imported accounts (Alex Mercer, Jane Smith, John Doe, Marcus Vance, Sarah Connor).*

![GPO security baseline created](screenshots/11-gpo-security-baseline-created.png)
*New GPO, **GPO_Corporate_Security_Baseline**, opened in the Group Policy Management Editor.*

![GPO password policy config](screenshots/12-gpo-password-policy-config.png)
*Password Policy: 90-day max age, 30-day min age, 12-character minimum length.*

![GPO account lockout policy](screenshots/13-gpo-account-lockout-policy.png)
*Account Lockout Policy: lockout after 5 invalid attempts, 10-minute lockout/reset duration.*

![PowerShell bulk user import and gpupdate](screenshots/14-powershell-bulk-user-import-gpupdate.png)
*`Import-Csv` piped into a loop calling `New-ADUser` for each row, followed by `gpupdate /force`.*

![Win11 static IP and DNS config](screenshots/15-win11-static-ip-dns-config.png)
*WIN11-CLIENT configured with a static IP (`192.168.1.20`) and DNS pointed at the DC (`192.168.1.10`) ahead of the domain join.*

![Win11 ping DC01 failed](screenshots/16-win11-ping-dc01-failed.png)
*First connectivity check to the DC fails (100% packet loss) — network adapter hadn't picked up the new settings yet.*

---

## 3. Windows 11 Client — Domain Join

Getting WIN11-CLIENT talking to the DC took a bit of troubleshooting before the join succeeded — worth documenting as a real-world example of diagnosing AD connectivity issues.

![Win11 network adapter status](screenshots/17-win11-network-adapter-status.png)
*Ethernet adapter shows "No network access" — the interface hadn't picked up a valid connection yet.*

![Win11 ping DC01 unreachable](screenshots/18-win11-ping-dc01-unreachable.png)
*Intermittent connectivity to the DC — "destination host unreachable" on some packets.*

![Win11 ping retry unreachable](screenshots/19-win11-ping-retry-unreachable.png)
*Same issue persists on a second attempt.*

![DC01 ipconfig NAT interface](screenshots/20-dc01-ipconfig-nat-interface.png)
*Checked the DC's own adapter config to rule out a DC-side networking problem.*

![Win11 ping DC01 successful](screenshots/21-win11-ping-dc01-successful.png)
*After correcting the adapter settings, ping to `192.168.1.10` succeeds with 0% loss.*

![Win11 DNS resolution defense.lab](screenshots/22-win11-dns-resolution-defense-lab.png)
*DNS resolution confirmed — `ping DEFENSE.LAB` also resolves and succeeds.*

![Win11 domain join welcome dialog](screenshots/23-win11-domain-join-welcome-dialog.png)
*"Welcome to the DEFENSE.LAB domain" — the join completes successfully.*

![Win11 whoami local user](screenshots/24-win11-whoami-local-user.png)
*Client still on its local account (`win11-client\win11lab-user`) prior to the join.*

---

## 4. Post-Join Configuration, GPO Enforcement & Security Auditing

With the client joined, credentials were reset, a second GPO locked down the desktop experience for standard users, and Event Viewer was used to confirm both policy enforcement and the resulting audit trail.

![PowerShell Get-ADUser and reset password](screenshots/25-powershell-get-aduser-reset-password.png)
*Resetting the `amercer` password via `Set-ADAccountPassword` and confirming account state with `Get-ADUser`.*

![Win11 Start Menu amercer account](screenshots/26-win11-start-menu-amercer-account.png)
*Windows 11 Start Menu confirming domain user login context for `amercer`.*

![Win11 whoami defense\amercer](screenshots/27-win11-whoami-defense-amercer.png)
*Logged into WIN11-CLIENT as the domain user `defense\amercer`.*

![PowerShell create Corporate OUs](screenshots/28-powershell-create-corporate-ous.png)
*Additional OUs (`Corporate_Workstations`, `Corporate_Users`) created via `New-ADOrganizationalUnit`.*

![PowerShell move AD objects into OUs](screenshots/29-powershell-move-adobjects-ous.png)
*WIN11-CLIENT's computer object and the `amercer` user object relocated into the new OUs via `Move-ADObject`; domain firewall profile disabled to simplify further connectivity testing.*

![GPO prohibit Control Panel settings](screenshots/30-gpo-prohibit-control-panel-settings.png)
*New GPO, **GPO_User_Security_Baseline**, enabling **Prohibit access to Control Panel and PC settings**.*

![Win11 gpupdate force success](screenshots/31-win11-gpupdate-force-success.png)
*Policy refresh applied successfully on the client ahead of testing enforcement.*

![Win11 GPO Control Panel restriction popup](screenshots/32-win11-gpo-control-panel-restriction-popup.png)
*Policy confirmed working — attempting to open a restricted setting triggers a "Restrictions" block dialog.*

![Event Viewer filter 4624/4625](screenshots/33-eventvwr-filter-4624-4625.png)
*Filtering the DC's Security log for logon-related event IDs `4624` (success) and `4625` (failure).*

![Event Viewer filtered logon events](screenshots/34-eventvwr-filtered-logon-events.png)
*Filtered results showing a clean run of successful logons tied to `DC01.DEFENSE.LAB`.*

![Event Viewer event 4624 general pane](screenshots/35-eventvwr-event-4624-general-pane.png)
*Drilling into a single `4624` event for full logon detail (account, logon type, authentication package).*

![PowerShell event 4624 amercer query](screenshots/36-powershell-event-4624-amercer-query.png)
*Early look at the DC's Security log, already capturing repeated logon events for the `amercer` account.*

---

## 5. Ubuntu Client — Domain Join via SSSD/Kerberos

Joining a Linux box to an AD domain is a different process than Windows — this uses `realmd`/SSSD to authenticate against the domain over Kerberos. Like the Windows client, initial networking needed troubleshooting first.

![Ubuntu NetworkManager and ip link](screenshots/37-ubuntu-networkmanager-ip-link.png)
*`ping` to the DC fails with "Network is unreachable" — the interface had no address assigned yet.*

![Ubuntu IP assignment, DNS, ping to DC01](screenshots/38-ubuntu-ip-assign-dns-ping-dc01.png)
*Manually assigned `192.168.1.30/24`, pointed `/etc/resolv.conf` at the DC, and confirmed connectivity.*

![Ubuntu ping defense.lab domain](screenshots/39-ubuntu-ping-defense-lab-domain.png)
*DNS resolution verified — `ping defense.lab` succeeds cleanly.*

![Ubuntu VBoxService resolution error](screenshots/40-ubuntu-vboxservice-resolution-error.png)
*Side effect of only pointing DNS at the AD server: package/service operations temporarily can't resolve public mirrors.*

![Ubuntu reboot inhibitor warning](screenshots/41-ubuntu-reboot-inhibitor-warning.png)
*A reboot attempt gets blocked by active systemd inhibitors (in-progress package operations/login session).*

![Ubuntu realm discover defense.lab](screenshots/42-ubuntu-realm-discover-defense-lab.png)
*`realm discover DEFENSE.LAB` confirms the realm is reachable and identifies the required SSSD packages.*

![Ubuntu realm join command](screenshots/43-ubuntu-realm-join-command.png)
*`realm join -U Administrator DEFENSE.LAB` — join completes successfully.*

![Ubuntu realm list and id amercer](screenshots/44-ubuntu-realm-list-id-amercer.png)
*`realm list` shows the machine as a configured Kerberos member; `id amercer@defense.lab` resolves the domain user's UID/GID correctly.*

---

## 6. Kali Linux — Initial Reconnaissance

With the domain built, the Kali VM was used to enumerate the environment the way an attacker (or a pentester) would — starting from basic network recon and moving into unauthenticated/authenticated enumeration against the DC.

![ADUC Ubuntu computer object](screenshots/45-aduc-ubuntu-computer-object.png)
*Confirming, from the DC side, that the Ubuntu box's computer object landed in the **Computers** container after its `realm join`.*

![Kali ping DC01 and DNS resolution](screenshots/46-kali-ping-dc01-dns-resolution.png)
*Baseline connectivity confirmed — both the DC's IP and `defense.lab` hostname respond.*

![Kali nmap port scan of DC01](screenshots/47-kali-nmap-port-scan-dc01.png)
*`nmap -sV` against the DC reveals the expected AD service fingerprint: DNS, Kerberos, RPC, NetBIOS, LDAP, SMB — and correctly fingerprints it as a Windows domain controller.*

![Kali enum4linux-ng not found](screenshots/48-kali-enum4linux-ng-not-found.png)
*`enum4linux-ng` isn't installed on this Kali build; falling back to the classic `enum4linux`.*

![Kali enum4linux null session start](screenshots/49-kali-enum4linux-null-session-start.png)
*`enum4linux` starts enumerating the target and correctly identifies the domain/workgroup name, `DEFENSE`.*

![Kali enum4linux access denied](screenshots/50-kali-enum4linux-access-denied.png)
*Unauthenticated enumeration attempts are correctly denied by the DC.*

![PowerShell set AD password for amercer](screenshots/51-powershell-set-ad-password-amercer.png)
*Back on the DC, resetting the `amercer` account password again as part of testing the account's exposure.*

![Kali enum4linux authenticated command](screenshots/52-kali-enum4linux-auth-command.png)
*First `enum4linux` attempt against the DC using `amercer` credentials (a shell quoting issue needed fixing along the way).*

---

## 7. Kali Linux — Authenticated Enumeration & Blue Team Detection

The final phase combines offense and defense: authenticated enumeration from Kali using domain credentials, and confirmation that the resulting activity is visible in the DC's own security audit log.

![Kali enum4linux session established](screenshots/53-kali-enum4linux-session-established.png)
*`enum4linux` with valid `amercer` credentials establishes an authenticated SMB session against the DC.*

![Kali enum4linux domain SID and users](screenshots/54-kali-enum4linux-domain-sid-users.png)
*Domain SID retrieved and full domain user enumeration begins.*

![Kali enum4linux user RID dump](screenshots/55-kali-enum4linux-user-rid-dump.png)
*Full RID dump of domain accounts (`Administrator`, `amercer`, `jdoe`, `jsmith`, `krbtgt`, `mvance`, `sconnor`), followed by share enumeration correctly denying access to `ADMIN$`/`C$` for this non-admin account.*

![Kali enum4linux share mapping](screenshots/56-kali-enum4linux-share-mapping.png)
*`NETLOGON` and `SYSVOL` (the default readable domain shares) map successfully; enumeration completes.*

![Kali crackmapexec package error](screenshots/57-kali-crackmapexec-package-error.png)
*Attempted to pivot to `crackmapexec`, which isn't installed on this Kali image.*

![Kali smbclient NETLOGON authenticated](screenshots/58-kali-smbclient-netlogon-authenticated.png)
*Fell back to `smbclient` to connect directly to `//192.168.1.10/NETLOGON` with the domain credentials.*

![Event Viewer find amercer in security log](screenshots/59-eventvwr-find-amercer-security-log.png)
*Back on the DC, searching the Security log for `amercer` activity turns up matching logon/logoff events.*

![Event Viewer event 4624 Kali network logon](screenshots/60-eventvwr-event-4624-kali-network-logon.png)
*The payoff: an authenticated `4624` NTLM logon event, sourced from `192.168.1.50` / workstation `KALI` — the DC's own logs caught the activity generated from the attacker box.*

---

## Key Takeaways

- **Full lifecycle coverage**: forest creation → OU design → bulk provisioning → GPO hardening → multi-OS domain joins → adversary simulation → log-based detection.
- **Cross-platform AD integration**: both a Windows 11 client and an Ubuntu client were joined to the same domain using their respective native mechanisms (native domain join vs. `realmd`/SSSD over Kerberos).
- **GPOs were verified, not just configured**: the Control Panel restriction policy was confirmed to actually block access on the client, not just applied and assumed to work.
- **Blue team validation closed the loop**: every notable action taken from the Kali VM against the DC — logons, enumeration — was cross-checked against the DC's own Security event log to confirm it was actually visible/auditable.
