# HaliDental Active Directory Home Lab

HaliDental is a dental clinic that doesn't exist. I made it up so I could practice real help desk work on it, with a Windows Server domain controller, a Windows 11 PC, 7 staff accounts and 6 tickets like the ones an IT support person gets every week.

Every step and screenshot is in the [full write-up (PDF)](HaliDental-AD-Lab.pdf). This page is the short version.

![Network diagram](screenshots/01-network-diagram.png)

Both machines are virtual and run in VMware Workstation 17 Pro on my laptop. DC01 handles Active Directory, DNS, DHCP and the shared folders for a domain called `halidental.local`. HD-PC01 is the computer the staff sign in on.

## Staff and groups

| Department | Staff | Group |
|---|---|---|
| Dentists | Sarah Smith, Omar Khan | GRP-Dentists |
| Hygienists | Maria Lopez, Emily Chen | GRP-Hygienists |
| Front Desk | Lisa Brown, Daniel Reyes | GRP-FrontDesk |
| Office | Tom Green | GRP-Office |

All four groups sit inside `GRP-AllStaff`. Add someone to their department and they get the all staff access too.

![OUs and security groups](screenshots/02-ous-and-groups.png)

## Shared folders and policies

Everyone can use `\\DC01\AllStaff`, but `\\DC01\Billing` is only for the front desk. I set that with NTFS permissions, giving each folder to one group.

![Billing folder permissions](screenshots/03-billing-permissions.png)

Group Policy takes care of the rest. Accounts lock for 30 minutes after 5 wrong passwords, and passwords need at least 8 characters with complexity on. Another policy connects AllStaff as the S: drive, so nobody has to type the network path.

![S: drive in This PC](screenshots/04-s-drive-mapped.png)

## Help desk tickets

### 1. Account locked out

Sarah typed the wrong password 5 times and got locked out. I opened her account in Active Directory Users and Computers, checked the unlock box and asked her to try again. She got in.

![Unlocking Sarah's account](screenshots/05-ticket1-unlock-account.png)

### 2. Password reset

Omar needed a new password. I gave him a temporary one and checked "User must change password at next logon", so I would never know the one he really uses. Windows asked him to change it as soon as he signed in.

![Resetting Omar's password](screenshots/06-ticket2-reset-password.png)

### 3. Access denied on a shared folder

Sarah had to open the Billing folder for a short time and got access denied. Nothing was broken. Only GRP-FrontDesk can open that folder, and she is in GRP-Dentists.

![Access denied on Billing](screenshots/07-ticket3-access-denied.png)

I added her to GRP-FrontDesk and had her sign out and back in, since new groups only apply at sign in. The folder opened. When she was done I took her out of the group again.

![Sarah added to GRP-FrontDesk](screenshots/08-ticket3-added-to-group.png)

### 4. New hire

Maya Patel started as a hygienist. I created her account with a temporary password and added her to GRP-Hygienists. At her first sign in she changed the password, and the S: drive was already there.

![Maya in her group](screenshots/09-ticket4-added-to-group.png)

### 5. Employee leaving

Later, Maya left the clinic. I disabled her account and moved it to Disabled Users. Moving an account to another OU doesn't change its groups, so I took her out of GRP-Hygienists too.

![Maya's account disabled](screenshots/10-ticket5-disabled.png)

### 6. Checking a Group Policy

The last one was making sure the S: drive policy really reaches the user. On HD-PC01 I ran `gpresult /r` and found it in the applied list. Then I ran `gpupdate /force` to refresh everything, and both updates finished with no errors.

![gpresult and gpupdate results](screenshots/11-ticket6-gpresult-gpupdate.png)

## Problems I ran into

My first server install crashed with a blue screen, `WHEA_UNCORRECTABLE_ERROR`. Changing the virtual disk from NVMe to SATA solved it.

![Blue screen during the install](screenshots/12-server-blue-screen.png)

With the lab almost done, I ran `ipconfig /all` on HD-PC01 and saw that the default gateway was empty. The PC could reach the server but had no way out to the internet.

![Default gateway empty](screenshots/13-gateway-empty.png)

The DHCP scope wasn't giving one out. I added `192.168.239.2` as the router in the scope options, renewed the address and pinged google.com. It replied.

![Gateway in place and ping working](screenshots/14-internet-works.png)

I also gave GRP-AllStaff access to Billing by mistake, which would have let the whole clinic in. I caught it before testing and left only the front desk.

---

Adrian Onofre · [Portfolio](https://javier-onofre.netlify.app/) · [LinkedIn](https://linkedin.com/in/javier-onofre-931aab2a8/)

All names and accounts in this lab are made up.
