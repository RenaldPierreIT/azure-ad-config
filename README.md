<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>

This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Step 1:
- Step 2:
- Step 3:
- Step 4:
- Step 5:
- Step 6:
- Step 7:

<h2>Deployment and Configuration Steps</h2>

<div align="center">
<h3>Setup Resources in Azure</h3>
</div>

Create the Domain Controller VM (Windows Server 2022) name it **DC-1**.

<!--Replace Pic 1--> 
<img src="https://i.imgur.com/gaAzjvb.png" height="75%" width="100%" alt="resource group"/>

<br>

<!--Replace Pic 2--> 
<img src="https://i.imgur.com/hubTfey.png" height="75%" width="100%" alt="vm ms server"/>

Create the Client VM (Windows 10) and name it **Client-1**. Deploy the VM into the same Resource Group (RG-AD) and VNet configured in the previous step.

<!--Replace Pic 3--> 
<img src="https://i.imgur.com/XyEmv8f.png" height="75%" width="100%" alt="vm windows"/>

Set Domain Controller’s Network Interface Card (NIC) Private IP address to be **static**

<!--Replace Pic 4--> 
<img src="https://i.imgur.com/KHU9kC4.png" height="75%" width="100%" alt="static ip"/>

<p>
Ensure that both VMs are connected to the same VNet. You can verify the network topology using Network Watcher.
</p>

<!--Replace Pic 5--> 
<img src="https://i.imgur.com/rFpHLdQ.png" height="75%" width="100%" alt="topology"/>

<br />

<div align="center">
<h3>Ensure Connectivity between the client VM and Domain Controller VM</h3>
</div>

<br />

Log in to **Client-1** using Remote Desktop and run `ping -t <IP address>` to continuously ping **DC-1’s** private IP address.

<!--Replace Pic 6--> 
<img src="https://i.imgur.com/bnPM9tX.png" height="75%" width="100%" alt="perpetual ping"/>

<p>
Log in to the Domain Controller and enable ICMPv4 traffic through the local Windows Firewall.
</p>

<!--Replace Pic 7--> 
<img src="https://i.imgur.com/ZpPyEkt.png" height="75%" width="100%" alt="enable ICMPv4"/>

Return to **Client-1** and verify that the ping to **DC-1** is successful.

<!--Replace Pic 8--> 
<img src="https://i.imgur.com/8o3OfjY.png" height="75%" width="100%" alt="ping success"/>

<br />

<h3 align="center">Install Active Directory</h3>

<br />
    
Login to **DC-1** and install Active Directory Domain Services (AD DS) role

<!--Replace Pic 9--> 
<img src="https://i.imgur.com/A1V9XJ5.png" height="75%" width="100%" alt="active directory install"/>

Promote **DC-1** to a Domain Controller.
<p>
This will turn your Windows Server 2022 VM into the central server responsible for managing your network's users, computers, security, and authentication through Active Directory.
</p>

<!--Replace Pic 10--> 
<img src="https://i.imgur.com/zi15fw4.png" height="75%" width="100%" alt="domain controller promotion"/>

Set up a new Active Directory forest using the domain name **myadproject.com** *(you can choose any domain name, but make sure to remember it for the next steps).*

<!--Replace Pic 11--> 
<img src="https://i.imgur.com/DCFUVrM.png" height="75%" width="100%" alt="set new forest"/>

Restart **DC-1**, then log back in using the following domain account:
- **Username**: myadproject.com\labuser

<!--Replace Pic 12--> 
<img src="https://i.imgur.com/7UakWMQ.png" height="75%" width="100%" alt="fqdn login"/>

<br />

<h3 align="center">Create an Admin and Standard User account in Active Directory.</h3>

<br />

In Active Directory Users and Computers (ADUC), create two Organizational Units (OUs): **_EMPLOYEES** and **_ADMINS**.

<!--Replace Pic 13--> 
<img src="https://i.imgur.com/cYmv0r7.png" height="75%" width="100%" alt="organizational unit"/>

<br />

<!--Replace Pic 14--> 
<img src="https://i.imgur.com/v02CBPI.png" height="75%" width="100%" alt="organizational unit"/>

Create a new employee account for **Jane Doe** with the username **jane_admin**.

<!--Replace Pic 15--> 
<img src="https://i.imgur.com/h546E6L.png" height="75%" width="100%" alt="admin creation"/>

Add **jane_admin** to the **Domain Admins** Security Group

<!--Replace Pic 16--> 
<img src="https://i.imgur.com/mnLwTgq.png" height="75%" width="100%" alt="security group"/>
 
Log out of DC-1, close the Remote Desktop connection, and log back in using **myadproject.com\jane_admin**. Use **jane_admin** as your administrator account going forward.

<!--Replace Pic 17--> 
<img src="https://i.imgur.com/xWZ4Kol.png" height="75%" width="100%" alt="admin login"/>

<br />

<h3 align="center">Join Client-1 to your Active Directory domain (myadproject.com).</h3>

<br />

In the Azure Portal, configure **Client-1’s DNS settings** to use **DC-1’s private IP address**.

<!--Replace Pic 18--> 
<img src="https://i.imgur.com/1KRsjI6.png" height="75%" width="100%" alt="client dns settings"/>

Restart **Client-1** from the Azure Portal.

Log in to **Client-1** via Remote Desktop using the original local administrator account (**labuser**), then join it to the domain. The computer will restart.

<!--Replace Pic 19--> 
<img src="https://i.imgur.com/50wszcP.png" height="75%" width="100%" alt="domain joining"/>

Log in to **DC-1** via Remote Desktop and verify that **Client-1** appears in Active Directory Users and Computers (ADUC), under the Computers container at the domain root.

Create a new OU named **_CLIENTS** and move **Client-1** into it.

<!--Replace Pic 20--> 
<img src="https://i.imgur.com/vB1n9m0.png" height="75%" width="100%" alt="active directory client verification"/>

<br />

<h3 align="center">Configure Remote Desktop on Client-1 to allow non-administrative users to connect.
</h3>

<br />

Log in to **Client-1** as `myadproject.com\jane_admin` and open System Properties.

- Select **Remote Desktop**.
- Allow **Domain Users** to access Remote Desktop.
- Verify that you can log in to Client-1 using a standard, non-administrative domain account.

<!--
> [!NOTE]
> In a production environment, this setting would typically be managed through Group Policy (GPO) to apply it across multiple computers at once.
--> 

<!--Replace Pic 21--> 
<img src="https://i.imgur.com/8BfpT3s.png" height="75%" width="100%" alt="remote desktop setup"/>

<br />

<h3 align="center">Create additional AD users and test logging in to Client-1 with one of them.</h3>

<br />
    
Log in to **DC-1** as jane_admin and open **PowerShell ISE** as an administrator. 
Create a new file and paste the contents of the provided PowerShell <a href="https://github.com/RenaldPierreIT/azure-ad-config/blob/main/adscript.ps1">Script</a> into it.

**Script**: [Script](https://github.com/RenaldPierreIT/azure-ad-config/blob/main/adscript.ps1)

<!--Replace Pic 22--> 
<img src="https://i.imgur.com/0i8uApf.png" height="75%" width="100%" alt="create users script"/>

<p>
Run the PowerShell script and observe the new user accounts being created in Active Directory.
</p>

<!--Replace Pic 23--> 
<img src="https://i.imgur.com/6QOGzs6.png" height="75%" width="100%" alt="observe create users script"/>

<p>Once the script finishes, open Active Directory Users and Computers (ADUC) to verify that the accounts were created in the appropriate OU. 
</p>
<p>Then, attempt to log in to Client-1 using one of the new accounts and the password specified in the script.
</p>

<!--Replace Pic 24--> 
<img src="https://i.imgur.com/ZZCfiCp.png" height="75%" width="100%" alt="employee user accounts"/>

<br />

<!--Replace Pic 25--> 
<img src="https://i.imgur.com/7gBpNzN.png" height="75%" width="100%" alt="employee user selection"/>

<br />

<!--Replace Pic 26--> 
<img src="https://i.imgur.com/cqsddjn.png" height="75%" width="100%" alt="employee user login"/>

<br />

<p>This officially concludes the Active Directory tutorial.</p>
