# Active Directory Home Lab

> 🚧 **Status: in progress.** The core lab and three help desk tickets are done. The last ticket (shared folder access) and Group Policy settings are next.

I built a small "fake company" network inside VirtualBox to practice the work an IT support / help desk team does every day: managing user accounts, joining PCs to a domain, and troubleshooting when things don't work.

The base build follows [Josh Madakor's Active Directory home lab tutorial](https://www.youtube.com/watch?v=MHsI8hJmggI) and uses [his user-creation script](https://github.com/joshmadakor1/AD_PS). On top of that I ran the build on newer versions (VirtualBox 7.2, Windows 10 22H2), fixed the problems I hit along the way, and added help desk ticket scenarios.

---

## What I built

```mermaid
flowchart TB
    NET["🌍 Internet"] --- HOST["My PC (VirtualBox NAT)"]
    HOST ---|"NIC 1: _INTERNET_<br/>IP from VirtualBox"| DC
    DC["🖥️ DC - Windows Server 2019<br/>AD DS · DNS · DHCP · NAT (RAS)<br/>Domain: mydomain.com"]
    DC ---|"NIC 2: INTERNAL NETWORK<br/>static 172.16.0.1/24"| SW["VirtualBox Internal Network"]
    SW --- C1["💻 CLIENT1 - Windows 10 Pro<br/>IP from DHCP (172.16.0.100)<br/>joined to mydomain.com"]
```

| Part | What it does (in plain words) |
|---|---|
| **DC** (domain controller) | The company's main server. It holds every user account and password, and every company computer. |
| **AD DS** (Active Directory) | The central list of users, computers and groups, and who can log in where. |
| **DNS** | The company "phone book". Turns names like `mydomain.com` into IP addresses. |
| **DHCP** | Hands out IP addresses automatically (range `172.16.0.100–200`), plus the gateway and DNS server. |
| **NAT** (Routing and Remote Access) | Lets the client reach the internet *through* the DC, like a home router. |
| **CLIENT1** | An employee PC that joins the domain and logs in with domain accounts. |

**Tools:** VirtualBox 7.2 · Windows Server 2019 · Windows 10 Pro · PowerShell

---

## Build steps

### 1. Domain controller networking
The DC has two network cards: one for the internet and one for the private company network. The internal one gets a **static IP** (servers need a fixed address so everyone can find them) and points DNS **at itself**, because the DC is the DNS server.

![Static IP on the DC's internal network card](images/01-dc-static-ip.png)

### 2. Active Directory and the domain
I installed AD DS and promoted the server to a domain controller in a new forest, **mydomain.com**. I read the two warnings during promotion: both are expected in this setup (one is about my internet adapter using DHCP, which is on purpose).

![Promoting the server to a domain controller](images/02-promote-to-dc.png)

I created an `_ADMINS` OU and my **own admin account** in Domain Admins, instead of using the built-in Administrator. That's how it's done in real companies: every admin's actions show up under their own name.

![My own admin account added to Domain Admins](images/03-own-admin-account.png)

### 3. NAT and DHCP
I added Remote Access (routing + NAT) so the client can reach the internet through the DC, then a DHCP scope `172.16.0.100–200` with router and DNS set to `172.16.0.1`, and authorized it in AD.

![Server roles on the DC](images/04-server-roles.png)

![DHCP authorized and scope created](images/05-dhcp-authorized.png)

> Note: the tutorial's diagram shows the DHCP gateway as `172.168.0.1`. That's a typo. It has to be the DC's internal IP, `172.16.0.1`, or clients get no internet.

### 4. Creating ~1,000 users with PowerShell
A PowerShell script reads a list of names, builds a username for each one (first initial + last name, e.g. `mzein`), and creates the accounts in a `_USERS` OU. This is how IT can onboard a large batch of people at once instead of clicking through each account.

![The user-creation script](images/06-powershell-script.png)

![The _USERS OU full of accounts](images/07-users-created.png)

### 5. Client PC joins the domain
CLIENT1 is only connected to the internal network. It received its IP, gateway and DNS automatically from my DHCP server:

![ipconfig on CLIENT1](images/08-client-got-ip-from-dhcp.png)

![Internet and domain name both resolve](images/09-internet-and-dns-working.png)

Then I renamed it and joined it to the domain:

![Joining mydomain.com](images/10-join-domain.png)

![Welcome to the mydomain.com domain](images/11-welcome-to-domain.png)

On the DC, CLIENT1 shows up both in the DHCP leases and as a domain computer in AD:

![DHCP lease for CLIENT1](images/12-dhcp-lease-on-dc.png)

![CLIENT1 in AD Computers](images/13-client-in-ad-computers.png)

### 6. Logging in as a domain user
I logged into CLIENT1 with my own account created by the script. The account lives on the server, not on the PC.

![Signing in to MYDOMAIN](images/14-login-to-domain.png)

![whoami shows mydomain\mzein](images/15-whoami.png)

---

## Problems I hit and how I fixed them

**1. Windows Server install froze on "Getting ready"**
- The VM was using a full CPU core, but nothing had been written to its disk for 35 minutes.
- The VirtualBox log said `VT-x is not available, falling back to NEM`: Windows on my PC had Hyper-V running (from Memory Integrity and WSL), which took the CPU's virtualization feature away from VirtualBox.
- **Fix:** turned off Memory Integrity and set `hypervisorlaunchtype off`, then restarted. VMs ran at full speed after that.

**2. VM stuck on a black screen after a restart**
- During setup, the VM rebooted and then showed nothing. The log showed the VM's firmware never loaded the boot files after the second restart.
- **Fix:** a cold start (discarding the frozen saved state) instead of resuming it. Setup continued normally.

**3. Client had internet but couldn't open websites by name**
- `ping google.com` said "could not find host". I tested one layer at a time:
  - `ping 172.16.0.1` worked, so the network to the DC was fine.
  - `ping 8.8.8.8` worked, so NAT and the internet were fine.
  - So the problem was **DNS name resolution**.
- The DC's DNS forwarders had two entries that Windows copied automatically during promotion (my home network's DNS servers), and they weren't reachable from inside the VM, so every lookup timed out.
- **Fix:** removed the dead forwarders and added `8.8.8.8` and `1.1.1.1`, then `ipconfig /flushdns` on the client.

---

## Help desk tickets

I practiced these like real tickets: the "user" reports a problem, I fix it on the DC, then I confirm on CLIENT1.

### ✅ #1001: "I forgot my password"
Reset the password and ticked **User must change password at next logon**, so IT never knows the user's final password.
- Lesson: the option was greyed out at first, because the script creates accounts with **Password never expires**, which overrides it. I cleared that first.

![Resetting the password](images/16-ticket-reset-password.png)

![The user is forced to pick a new password](images/17-ticket-must-change.png)

### ✅ #1002: "My account is locked"
Account lockout is off by default, so I first set a lockout policy in the **Default Domain Policy** (5 wrong attempts), locked the account on purpose, then unlocked it in AD.
- Lesson: if the user still knows their password, **only unlock**. Resetting the password too just confuses them.

![Account locked out](images/18-ticket-locked-out.png)

![Unlocking the account in AD](images/19-ticket-unlock.png)

### ✅ #1003: "Employee left the company" (offboarding)
Disabled the account (instead of deleting it, so files and history are kept), added a note in the description, and moved it to a `_DISABLED` OU.

![Disabled account with a note](images/20-ticket-disabled.png)

![Disabled account can't log in](images/21-ticket-disabled-login.png)

### 🚧 #1004: "Accounting needs a shared folder" (in progress)
Create a security group, a shared folder on the DC, give only that group access, and test from CLIENT1.

---

## 🚧 Next steps
- [ ] Ticket #1004: shared folder access through a security group
- [ ] Group Policies: e.g. block USB storage, company wallpaper, mapped network drive
- [ ] Maybe later: a ticketing system (osTicket) to log tickets like a real help desk

---

## What I learned
- How a Windows domain fits together: AD, DNS, DHCP and NAT each have a clear job, and most "can't join / can't log in" problems come back to DNS.
- Troubleshooting one layer at a time (network → internet → DNS) finds the real cause faster than guessing.
- Small details matter in real tickets: "password never expires" vs "must change at next logon", unlock vs reset, disable vs delete.

> **Lab-only shortcuts:** all script users share the password `Password1`, passwords never expire, and the PowerShell execution policy was set to `Unrestricted`. That's fine in an isolated lab, but a real company would use unique temporary passwords, password expiry and a stricter execution policy.
