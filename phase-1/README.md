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

<img width="1378" height="702" alt="Screenshot 2026-05-23 at 2 13 25 PM" src="https://github.com/user-attachments/assets/c3334e5b-be40-432e-973e-6c8be827b966" />

## Step 2 — Disable the Windows Firewall










