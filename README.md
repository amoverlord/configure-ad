<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Active Directory Deployed in the Cloud (Azure)</h1>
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
- Windows 11 Pro

<h2>What I Did</h2>

- Created a server (DC-1) and employee computer (Client-1) within the same Resource Group.
- Client-1's DNS setting points to DC-1's private IP
- Able to Remote Desktop to both machines for testing purposes.
- Client-1 can reach DC-1 over the private network
- Install Active Directory DS role and promote DC-1 as the host server.
- DNS and Joining Client-1 to the Domain


<h2>Deployment and Configuration Steps</h2>

<p>
<img width="1552" height="472" alt="vmSetup" src="https://github.com/user-attachments/assets/035bf6ca-8e3f-452c-bc24-5d1efe22f583" />

</p>
<p>
Built the network within Azure by creating a Resource Group named AD-Lab-RG. Then set up the virtual network named AD-Lab-Vnet and created a new subnet named AD-Lab-Subnet. When creating DC-1, I used Windows Server 2022 Datacenter with 2 vCPUs / 4 GB RAM and placed it in the Resource group. DC-1's primary private IP was adjusted from Dynamic to Static to ensure the address couldn't shift and accidentally lose track of Client-1. <br />
Client-1 was created next using Windows 11 Pro and placed within the same Resource group. 
  <br /> 
  <br />
An Admin account was created on DC-1 for connecting with Remote Desktop.
</p>
<br />

<p>
<img width="1037" height="1032" alt="image" src="https://github.com/user-attachments/assets/5257dc39-68b7-487d-81a5-316acb0e203b" />
<img width="1295" height="987" alt="image" src="https://github.com/user-attachments/assets/e2dcb1ee-a8fc-431f-9dd3-9c16dea656a1" />
</p>

<p>
I tested both computers via Remote Desktop and ran ipconfig /all to ensure proper setup. Confirmed both and moved on to the next step of checking the connection between the two. 
</p>
<br />

<p>
<img width="752" height="737" alt="pingSucess" src="https://github.com/user-attachments/assets/c211cc16-7a4c-4c77-a6a0-08f52c5cde8e" />
</p>
<p>
On Client-1 via PowerShell, I ran ping pointing to DC-1's private IP. At first, the ping returned blocked and after a bit of research learned that a rule with Windows Defender Firewall maybe the roadblock. I accessed Windows Defender on DC-1  and enabled the rule named File and Printer Sharing (Echo Request) and scoped it to just the subnet without turning the whole firewall off. 
  <br />
  <br />
Re-ran ping on Client-1 and had success.
</p>
<br />
<p>I went back into Azure, opened Client-1's network interface, and saved the custom DNS server to DC-1's private IPv4 address. </p>
<br />

<p>
  <img width="1102" height="337" alt="dc1ADInstalled" src="https://github.com/user-attachments/assets/3b24e58d-3005-4192-a486-6aa578d41956" />

</p>
<p>Server Manager showing AD DS installed on DC-1.</p>
<br />

<p>
  <img width="932" height="656" alt="dc1DomainController" src="https://github.com/user-attachments/assets/8ad0af2a-f359-4191-ba6e-c103e24d1cde" />
<img width="942" height="670" alt="dnsZone" src="https://github.com/user-attachments/assets/b7cb7576-6f5e-495d-8d4a-5ccdbaf121be" />

</p>
<p>DC-1 is promoted as the first domain controller in the forest. The AD-integrated DNS zone exists. A domain account context was created as (ADLAB\Administrator), and is able to sign in. ADUC, DNS Manager, and Group Policy Management all open successfully.
</p>
<br />

<p>
  <img width="1157" height="1001" alt="dc1Whoami" src="https://github.com/user-attachments/assets/87f55402-ea1d-45d4-9740-3f31664917a8" />
  After running Powershell, output for whoami returns as follows. While nslookup finds the domain and the LDAP SRV record. 
</p>
<br />

<p>
  <img width="1417" height="772" alt="client1IpConfig" src="https://github.com/user-attachments/assets/52f31094-fd38-4108-8b6d-2ea00dd55f87" />
Client-1 uses DC-1 for DNS. Next, Client-1 joined the domain and can sign in with a domain account (administrator). 
</p>

<p>
  <img width="997" height="697" alt="client1ClientFolder" src="https://github.com/user-attachments/assets/f2af007f-a97f-4619-9c2b-28831d4fcdaf" />
In ADUC, I created the Organizational Unit labeled "_CLIENTS" and joined Client-1 to it. 
</p>

<p>
  <img width="1460" height="602" alt="client1WhoTestReturn" src="https://github.com/user-attachments/assets/521116b1-966c-4653-8807-443243045999" />
In PowerShell, nltest and Test-ComputerSecureChannel both succeed.
</p>
<br />




