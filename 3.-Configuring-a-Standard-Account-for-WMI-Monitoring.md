## Create a user account:

* Open Active Directory users and computers
* Right click an OU of your choice and select New -> User
* Create the user as a normal user and set the user email address to wmiuser@domain.local (Replace domain.local with your domain)
* Make sure Member of is set to Domain Users so that the user is in a valid group.

## Create the Group Policy Object:

* Open the Group Policy Management
* Create a new GPO and name it WMI Access
* Link it to the relevant OU for your Citrix Session Servers
* Make sure that the GPO will be applied to all machines in the Citrix Session Server OU

## Settings GPO:
* DCOM
* * Right-click WMI Access (which is the GPO we just created), select Edit
* * Go to Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options
* * Select Properties at: DCOM: Machine Access Restrictions in Security Descriptor Definition Language (SDDL) syntax
* * Check the Define this policy setting
* * Select Edit Security …
* * Click Add …
* * Under Enter the object names to select: Enter wmiuser and click Check Names. The user is now filled in automatically
Click OK
* * Select wmiuser (wmiuser@ISL.local)
* * Under Permissions: Tick Allow on both Local Access and Remote Access
* * Click OK
* * Click OK
* * Select Properties under: DCOM: Machine Launch Restrictions in Security Descriptor Definition Language (SDDL) syntax
* * Check Define this policy setting
* * Select Edit Security …
* * Click Add …
* * Under Enter the object names to select: Enter ISLwmiuser and click Check Names. The user is now filled in automatically
* * Click OK
* * Select wmiuser (wmiuser@ISL.local)
* * Under Permissions: Tick Allow at Local Launch, Remote Launch, Local Activation and Remote Activation
* * Click OK
* * Click OK
* Firewall
* * Right-click WMI Access (the GPO we just created), select Edit
* * Go to Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Windows Firewall with Advanced Security
* * In the right pane, expand Windows Firewall with Advanced Security until Inbound Rules visible. Right-click on it
* * Choose New Rule …
* * Select Predefined and Windows Management Instrumentation (WMI) in the list
* * Click Next
* * Tick all the Windows Management Instrumentation-rules in the list (usually 3 pieces)
* * Click Next
* * Select Allow The Connection
* * Click Finish

## Rights for WMI namespace:
These settings can not be done with a regular GPO. For a user who is not Admin this step is critical and must be done exactly as instructed below. If not properly done, login attempts via WMI results in Access Denied. This will be required to be performed on the Golden Image for your Non-Persistent machines or on each Persistent machine.

* Write wmimgmt.msc in command prompt
* Right-click WMI Control, and select Properties
* Select the Security tab
* Select Root of the tree and click on Security
* Click Add …
* Under Enter the object names to select: Enter ISLwmiuser and click Check Names. The user is now filled in automatically
* Click OK
* Select wmiuser (wmiuser@ISL.local)
* Select Allow for Execute Methods, Enable Account, Remote Enable and Read Security under Permissions for wmiuser
* Mark wmiuser and click Advanced
* Under the Permission tab: Select wmiuser
* Click Edit
* Under Applies To-list: Choose This namespace and all subnamespaces. It is very important that the rights are applied recursively down the entire tree!
* Click OK
* Click OK
* Click OK
* Click OK