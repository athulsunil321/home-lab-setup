# home-lab-setup
Documentation of my Windows Server &amp; Active Directory home lab# Home Lab – Windows Server & Active Directory

A hands-on practice environment I built to develop and demonstrate IT Support skills,
including user account management, system administration, and remote support workflows.

## 🎯 Purpose
This lab simulates a small office IT environment to practice the day-to-day tasks of an
IT Support / Desktop Support / Help Desk role in a safe, self-managed setup.

## 🖥️ Environment & Tools
| Component | Specification |
|-----------|----------------|
| Hypervisor  | VirtualBox (free) |
| Domain Controller | Windows Server 2019/2022 (Evaluation) |
| Client Machines | Windows 10 & Windows 11 VMs |
| Directory Service | Active Directory Domain Services (AD DS) |
| DHCP | Configured on Server Role |
| DNS | Configured on Server Role |
| Remote Support | Remote Desktop, AnyDesk, TeamViewer |
| Documentation | This repository (Markdown + screenshots) |

## ✔ Task Checklist (what I practiced)
- [x] Installed and configured Windows Server with AD Domain Services
- [x] Set the server as Domain Controller (FQDN: `home.lab`)
- [x] Created Organizational Units (e.g., `IT`, `HR`, `Ops`)
- [x] Created and disabled domain user accounts
- [x] Reset user passwords and unlocked accounts
- [x] Added users to security groups (e.g., `VPN Users`, `Staff`)
- [x] Joined Windows 10/11 machines to the domain
- [x] Configured shared folders with NTFS permissions
- [x] Assigned static IPs and verified DHCP/DNS resolution
- [x] Tested help-desk scenarios: broken login, locked account, joining a PC, shared drive access


### Scenario 1: User Account Creation & Password Reset
1. Open **Active Directory Users and Computers**.
2. Right-click the `IT` OU → **New → User**.
3. Fill in first/last name and user logon name → set a temporary password
   [Add screenshot here]
4. Troubleshoot: user forgot password → Unlock + Reset Password
   [Add screenshot here]

### Scenario 2: Joining a Windows 11 Client to the Domain
1. Ensure the client's DNS points to the server (e.g., `192.168.x.x`)
2. Open **Settings → System → About → Rename this PC (Advanced)**
3. Select "Domain" and join `dc.lab.local` with admin credentials
4. Restart and sign in with a domain account
   [Add screenshot here]

### Scenario 3: Shared Folder Permissions
1. Created folder `\\dc.lab.local\shared\HR` on the server
2. Set NTFS permissions: HR group = Full Control, Staff = Read
3. Tested access from a domain-joined client
   [Add screenshot here]

## utti Troubleshooting I Practiced
- **"The username or password is incorrect"** → checked Caps Lock, verified domain account, reset password via AD
- **"Cannot find the domain controller"** → verified the client's DNS points to the server
- **Client can't see shared drives** → verified NTFS + Share permissions and re-added credentials
- **Slow login** → checked group policy-driven startup items and network drives

##  Key Commands Learned
```powershell
# View AD users
Get-ADUser -Filter * -Properties *

# Reset a password
Set-ADAccountPassword -Identity "first.last"

# Unlock an account
Unlock-ADAccount -Identity "first.last"

# Check IP / DNS config
ipconfig /all

