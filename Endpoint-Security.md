
## Windows Built-in Local Accounts

### Adminitrator

+ The default local Administrator account is a user account for system administration. Every computer has an Administrator account (SID S-1-5-domain-500, display name Administrator). The Administrator account is the first account that is created during the Windows installation.

+ The default Administrator account can't be deleted or locked out, but it can be renamed or disabled.

+ As a security best practice, use your local (non-Administrator) account to sign in and then use Run as administrator to accomplish tasks that require a higher level of rights than a standard user account. Don't use the Administrator account to sign in to your computer unless it's entirely necessary. 

### System

+ The SYSTEM account is used by the operating system and by services running under Windows.

+ It's an internal account that doesn't show up in User Manager, and it can't be added to any groups.

### Network Service

+ The NETWORK SERVICE account is a predefined local account used by the service control manager (SCM).

+ A service that runs in the context of the NETWORK SERVICE account presents the computer's credentials to remote servers. 

### Local Service

+ The LOCAL SERVICE account is a predefined local account used by the service control manager.

+ It has minimum privileges on the local computer and presents anonymous credentials on the network.

### Guest

+ The Guest account lets occasional or one-time users, who don't have an account on the computer, temporarily sign in to the local server or client computer with limited user rights.

+ By default, the Guest account is disabled and has a blank password. 

+ Since the Guest account can provide anonymous access, it's considered a security risk. For this reason, it's a best practice to leave the Guest account disabled, unless its use is necessary.


## Windows Event Logs

### Run-time requirements

Windows Event Log is included in the operating system beginning with Windows Vista and Windows Server 2008.

### How to access Event Log?

#### Using Event Viewer

+ Simply type `Event Viewer` to the Start Menu

+ Run `eventvwr` in the Command Prompt

### Log Types

#### System

Logs created by the operating system

#### Application

Logged by an application hosted locally

#### Setup

Logs created in the process of installing or changing the Windows installation

#### Security

Logs related to logins, privileges, and other similar events

#### Forwarded Events

Events forwarded by other computers

#### Applications and Services Logs

Logs of the individual applications and Hardware Events. Logs from PowerShell and other command lines will also be stored here.

### Reference

[Event to monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)


