<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
<p>This project outlines how I built two computers in Azure that live on the same private network so they can talk to each other:</p>

- DC-1 = the front desk, which will manage logins and permissions for everyone.
- Client-1 = meant to simulate an everyday computer, similar to one that an employee would use.
- They will need a private network to talk, and Client-1 needs to know DC-1's DNS to find it.
These computers will be used later on another project.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- DC-1 and Client-1 are in the same VNet and subnet
- DC-1 has a static private IP
- Client-1's DNS setting points to DC-1's private IP
- Able to Remote Desktop both machines
- Client-1 can reach DC-1 over the private network

<h2>Deployment and Configuration Steps</h2>

<p>
<img width="1552" height="472" alt="vmSetup" src="https://github.com/user-attachments/assets/035bf6ca-8e3f-452c-bc24-5d1efe22f583" />

</p>
<p>
Built the network within Azure by creating a Resource Group named AD-Lab-RG. Then set up the virtual network named AD-Lab-Vnet and created a new subnet named AD-Lab-Subnet. When creating DC-1, I used Windows Server 2022 Datacenter with 2 vCPUs / 4 GB RAM and placed it in the Resource group. DC-1's primary private IP was adjusted from Dynamic to Static to ensure the address couldn't shift and accidentally lose track of Client-1. <br />
Client-1 was created next using Windows 11 pro and placed within the same Resource group. <br /> 
An Admin account was created on DC-1 for connecting with Remote Desktop 
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
