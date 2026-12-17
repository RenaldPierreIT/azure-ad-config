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

- Step 1: Setup Resources in Azure
- Step 2: Ensure Connectivity between the client VM and Domain Controller VM
- Step 3: Install Active Directory (AD)
- Step 4: Create an Admin and Standard User account in AD
- Step 5: Join Client-1 to the Active Directory domain (i.e., myadproject.com)
- Step 6: Configure Remote Desktop on Client-1 to allow non-admin users to connect
- Step 7: Create additional AD users and test logging in to Client-1 with one of them

<h2>Deployment and Configuration Steps</h2>

<div align="center">
<h3>Setup Resources in Azure</h3>
</div>

<br>

Create the Domain Controller VM (Windows Server 2022) name it **DC-1**.

<img width="2876" height="1564" alt="Pic" src="https://github.com/user-attachments/assets/30c8ce44-23c2-4c75-b354-2ca8170fafcc" />

<br>

<img width="2880" height="1562" alt="Pic2" src="https://github.com/user-attachments/assets/8e12d93d-a776-44a2-b926-93f5edce818a" />

Create the Client VM (Windows 10) and name it **Client-1**. Deploy the VM into the same Resource Group (RG-AD) and VNet configured in the previous step.

<img width="2880" height="1564" alt="Pic3" src="https://github.com/user-attachments/assets/8a689d3f-3624-409e-a82c-9c2803ccbffe" />

Set Domain Controller’s Network Interface Card (NIC) Private IP address to be **static**

<img width="2852" height="1250" alt="Pic4" src="https://github.com/user-attachments/assets/e82c14e9-fa37-4686-97e8-ef197ccd88b1" />

<p>
Ensure that both VMs are connected to the same VNet. You can verify the network topology using Network Watcher.
</p>

<img width="2854" height="1556" alt="Pic5" src="https://github.com/user-attachments/assets/50d2d989-3b83-47cf-9934-cf92af68dce9" />

<br />

<div align="center">
<h3>Ensure Connectivity between the client VM and Domain Controller VM</h3>
</div>

<br />

Log in to **Client-1** using Remote Desktop and run `ping -t <IP address>` to continuously ping **DC-1’s** private IP address.

<img width="1716" height="734" alt="Pic6" src="https://github.com/user-attachments/assets/7c36b7c2-5d73-4e41-b218-5056bda86397" />

<p>
Log in to the Domain Controller and enable ICMPv4 traffic through the local Windows Firewall.
</p>

<img width="2880" height="1568" alt="Pic7" src="https://github.com/user-attachments/assets/347d3c48-f604-457c-a825-c45d919ad983" />

Return to **Client-1** and verify that the ping to **DC-1** is successful.

<img width="1720" height="738" alt="Pic8" src="https://github.com/user-attachments/assets/34774f8d-7946-4e32-a427-fecc805d3cb7" />

<h3 align="center">Install Active Directory</h3>

<br />
    
Login to **DC-1** and install Active Directory Domain Services (AD DS) role

<img width="2876" height="1716" alt="Pic9" src="https://github.com/user-attachments/assets/465ecaa6-b5da-4e47-b67d-ab5657fbd929" />

Promote **DC-1** to a Domain Controller.
<p>
This will turn your Windows Server 2022 VM into the central server responsible for managing your network's users, computers, security, and authentication through Active Directory.
</p>

<img width="2872" height="1722" alt="Pic10" src="https://github.com/user-attachments/assets/89aa9451-3373-406a-a5cd-cb72a9d996d4" />

Set up a new Active Directory forest using the domain name **myadproject.com** *(you can choose any domain name, but make sure to remember it for the next steps).*

<img width="2874" height="1716" alt="Pic11" src="https://github.com/user-attachments/assets/1922b58d-b116-4de0-97f7-e45dfb676737" />

Restart **DC-1**, then log back in using the following domain account:
- **Username**: myadproject.com\labuser

<img width="1205" height="632" alt="Pic12" src="https://github.com/user-attachments/assets/67b1e0d6-59be-4bbe-9dd2-b78f74795a1e" />

<br />

<h3 align="center">Create an Admin and Standard User account in Active Directory.</h3>

<br />

In Active Directory Users and Computers (ADUC), create two Organizational Units (OUs): **_EMPLOYEES** and **_ADMINS**.

<img width="1111" height="687" alt="Pic13" src="https://github.com/user-attachments/assets/725eb3e7-8b63-4736-8ca1-8996e0a89dd2" />

<br />

<img width="1112" height="677" alt="Pic14" src="https://github.com/user-attachments/assets/28231330-6469-493c-9df7-f753f8620fe5" />

Create a new employee account for **Jane Doe** with the username **jane_admin**.

<img width="1530" height="1062" alt="Pic15" src="https://github.com/user-attachments/assets/5f2f3f4c-4326-404e-80c1-2623577ab754" />

Add **jane_admin** to the **Domain Admins** Security Group

<img width="1115" height="720" alt="Pic16" src="https://github.com/user-attachments/assets/01c53c09-df83-48b3-8187-27048524b1ce" />
 
Log out of DC-1, close the Remote Desktop connection, and log back in using **myadproject.com\jane_admin**. Use **jane_admin** as your administrator account going forward.

<img width="1082" height="572" alt="Pic17" src="https://github.com/user-attachments/assets/cbf4fdf9-ec8a-437a-aac2-3372cfdd6cd2" />

<br />

<h3 align="center">Join Client-1 to your Active Directory domain (myadproject.com).</h3>

<br />

In the Azure Portal, configure **Client-1’s DNS settings** to use **DC-1’s private IP address**.

<img width="1116" height="652" alt="Pic18" src="https://github.com/user-attachments/assets/2f2954c4-1cb3-46ea-9488-81ebd4bad6d8" />

Restart **Client-1** from the Azure Portal.

Log in to **Client-1** via Remote Desktop using the original local administrator account (**labuser**), then join it to the domain. The computer will restart.

<img width="2874" height="1714" alt="Pic19" src="https://github.com/user-attachments/assets/d799e660-f8bc-4fb2-8232-bdc747e333bc" />

Log in to **DC-1** via Remote Desktop and verify that **Client-1** appears in Active Directory Users and Computers (ADUC), under the Computers container at the domain root.

Create a new OU named **_CLIENTS** and move **Client-1** into it.

<img width="2840" height="1718" alt="Pic20" src="https://github.com/user-attachments/assets/b337384e-60c3-4b3c-b08c-6af4a40ac4af" />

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

<img width="2878" height="1716" alt="Pic21" src="https://github.com/user-attachments/assets/8b933a18-6175-4323-91d9-24bac1eb2a88" />

<br />

<h3 align="center">Create additional AD users and test logging in to Client-1 with one of them.</h3>

<br />
    
Log in to **DC-1** as jane_admin and open **PowerShell ISE** as an administrator. 
Create a new file and paste the contents of the provided PowerShell <a href="https://github.com/RenaldPierreIT/azure-ad-config/blob/main/adscript.ps1">Script</a> into it.

<img width="2582" height="1502" alt="Pic22" src="https://github.com/user-attachments/assets/e1d003da-d692-4944-b142-3ebc442c182e" />

<p>
Run the PowerShell script and observe the new user accounts being created in Active Directory.
</p>

<img width="2878" height="1712" alt="Pic23" src="https://github.com/user-attachments/assets/8a609dd0-7ab2-4818-aab0-cc0fc9e70249" />

<p>Once the script finishes, open Active Directory Users and Computers (ADUC) to verify that the accounts were created in the appropriate OU. 
</p>
<p>Then, attempt to log in to Client-1 using one of the new accounts and the password specified in the script.
</p>

<img width="2840" height="1720" alt="Pic24" src="https://github.com/user-attachments/assets/b2a51aff-d87d-4ff0-89b0-92da143d1603" />

<br />

<img width="1111" height="605" alt="Pic25" src="https://github.com/user-attachments/assets/3592e951-8469-430b-a9c5-9e3f8a8a6312" />

<br />

<img width="2846" height="1800" alt="Pic26" src="https://github.com/user-attachments/assets/b3c4d5ae-f1a0-4198-bd2a-0a1487e399f2" />

<br />
<br />

<p>This officially concludes the Active Directory tutorial.</p>
