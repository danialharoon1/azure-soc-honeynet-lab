# Phase 1 — Exposure & Detection

## Objective

The objective of Phase 1 was to build a honeynet in Microsoft Azure 
by intentionally exposing a Windows Virtual Machine to the public 
internet. The goal was to attract real-world attackers and capture 
their attack traffic in Microsoft Sentinel. By disabling the Windows 
Firewall and opening all inbound NSG (Network Security Group) rules, 
the VM was left completely vulnerable to allow automated bots and 
malicious actors to discover and attack it. The captured logs were 
then analyzed using KQL (Kusto Query Language) and visualized on a 
world map to identify where attack traffic was originating from.

<img width="1149" height="585" alt="Architecture" src="https://github.com/user-attachments/assets/bc0d511a-1bb1-47f9-b887-4a02d6597fe0" />

---

## Step 1 — Azure Setup

Before creating the Virtual Machine, I first set up the foundational 
Azure infrastructure. I created a **Resource Group** to house all 
of the lab resources in one place. Inside that Resource Group, I 
created a **Virtual Network (VNet)** which acts as the private 
network that the VM would live in. Finally I deployed a **Windows 
Virtual Machine** inside that Virtual Network.

<img width="1240" height="703" alt="Screenshot 2026-05-23 at 2 31 15 PM" src="https://github.com/user-attachments/assets/e55df0ff-6f44-40cb-95aa-f229c4861cb3" />

## Step 2 — Open NSG Inbound Rules

After the Virtual Machine was set up, I configured the **Network 
Security Group (NSG)** rules to allow all inbound traffic into the 
VM. I did this by creating an inbound rule that allowed any protocol, 
any port, and any source IP address (0.0.0.0/0) to connect to the 
machine.

This essentially removed all network level protection from the VM, 
making it visible and accessible to anyone on the internet. The 
purpose of this was to attract automated bots and malicious actors 
so that their attack traffic could be captured and analyzed in 
Microsoft Sentinel.

<img width="573" height="667" alt="Screenshot 2026-05-23 at 3 10 11 PM" src="https://github.com/user-attachments/assets/47be15af-a88c-472f-acee-2b6febba805c" />

## Step 3 - Disable Windows Firewall

After the Virtual Machine was deployed, I started it up and logged 
in via **RDP (Remote Desktop Protocol)**. Once inside the VM, I 
disabled the Windows Firewall by opening the Run dialog and typing 
**wf.msc** to open the **Windows Defender Firewall with Advanced 
Security** console. From there I navigated to **Windows Defender 
Firewall Properties** and turned the firewall off for all three 
profiles:

- **Domain Profile** — turned Off
- **Private Profile** — turned Off
- **Public Profile** — turned Off

Disabling the firewall removed the last layer of host-based 
protection on the VM, making it fully exposed to any inbound 
traffic from the internet. Combined with the open NSG rules from 
Step 2, the VM was now completely visible and vulnerable to 
attackers.

<img width="450" height="537" alt="FIREWALL1" src="https://github.com/user-attachments/assets/f4c34de8-4fd6-4b1d-a4f2-775821c02bdf" />

## Step 4: Connect Log Analytics Workspace

I created a **Log Analytics Workspace** inside the same Resource 
Group as the Virtual Machine. Log Analytics Workspace acts as the 
central hub that collects and stores all the logs from the VM.

To get the VM's logs flowing into the workspace, I connected it 
through **Microsoft Sentinel (now accessed via the Microsoft 
Defender portal)**. Inside Sentinel I set up the **Windows Security 
Events** data connector which installed the **Azure Monitor Agent** 
on the VM and created a **Data Collection Rule (DCR)**. This told 
Azure to collect Windows Security Events from the VM and send them 
to the Log Analytics Workspace.

Windows Security Events include critical events such as:
- **Event ID 4624** — Successful login
- **Event ID 4625** — Failed login (attacker activity)
- **Event ID 4648** — Logon using explicit credentials

Without this step, no logs would flow into Sentinel and attack 
traffic would not be visible.












