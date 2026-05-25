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

<img width="1400" height="704" alt="Screenshot 2026-05-24 at 2 35 02 PM" src="https://github.com/user-attachments/assets/241f985d-c108-4d9a-a1cf-426fd739ceae" />

## Step 5: Create Watchlist

To be able to visualize where attacks were coming from on a world 
map, I needed to enrich the raw attacker IP addresses with geographic 
location data. I did this by creating a **Watchlist** in Microsoft 
Sentinel using a **GeoIP CSV file** sourced from 
**Josh Madakor's** cybersecurity lab resources.

The CSV file contained a comprehensive list of IP network ranges 
mapped to their geographic locations including:
- **City and Country**
- **Latitude and Longitude**

Once the watchlist was uploaded, it could be joined against the 
failed login event logs using KQL queries. This allowed each 
attacker IP address to be matched against the GeoIP data and 
enriched with their real world geographic location, which was 
then used to plot them on the attack map.

<img width="1440" height="707" alt="Screenshot 2026-05-24 at 2 44 36 PM" src="https://github.com/user-attachments/assets/8ab7de4b-9d88-490d-a30d-8f5b991071e0" />

## Step 6 — Running KQL Queries to Analyze Attack Traffic

Once the GeoIP watchlist was uploaded, I used **KQL (Kusto Query 
Language)** in Log Analytics Workspace to query the incoming 
security event logs and analyze the attack traffic.

I started with a simple query to isolate all failed login attempts 
using **Event ID 4625:**

```kql
SecurityEvent
| where EventID == 4625
| order by TimeGenerated desc
```

This returned all failed login attempts against the VM ordered by 
most recent first. From there I expanded the query to enrich each 
attacker IP address with geographic location data from the GeoIP 
watchlist using the **ipv4_lookup** function:

```kql
let GeoIPDB_FULL = _GetWatchlist("geoip");
let WindowsEvents = SecurityEvent
| where EventID == 4625
| order by TimeGenerated desc
| evaluate ipv4_lookup(GeoIPDB_FULL, IpAddress, network);
WindowsEvents
| project TimeGenerated, Computer, AttackerIp = IpAddress, 
  cityname, countryname, latitude, longitude
```

This query:
- Pulled all failed login attempts **(Event ID 4625)**
- Matched each attacker IP against the **GeoIP watchlist**
- Returned the attacker's **city, country, latitude and longitude**
- This enriched data was then used to plot attackers on the world map

I also ran additional queries to further analyze the attack patterns:

```kql
// Top attacking IPs by volume
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by IpAddress
| sort by Attempts desc
```

```kql
// Attack volume over time by hour
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by bin(TimeGenerated, 1h)
| sort by TimeGenerated desc
```

```kql
// Usernames attackers were attempting to use
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by Account
| sort by Attempts desc
```

These queries helped identify:
- **Which IPs** were attacking most aggressively
- **When** attack traffic was peaking
- **What usernames** attackers were attempting to use
  
<img width="1440" height="813" alt="Screenshot 2026-05-24 at 2 55 03 PM" src="https://github.com/user-attachments/assets/82ec161d-593f-4308-aceb-55e8223f4c38" />

## Step 7: Build Attacker Map

To visually display where attack traffic was originating from, I 
created a custom **Workbook** in Microsoft Sentinel accessed via 
the **Microsoft Defender portal**. Inside the workbook I added a 
**Map Visualization** and used the KQL query provided by 
**Josh Madakor** which enriched attacker IP addresses with 
geographic data from the GeoIP watchlist. The query used the 
**latitude** and **longitude** fields to plot each attacker's 
location as a bubble on the world map. The bubble size was scaled 
based on the number of attempts from each location, meaning the 
more attacks from a location the larger the bubble appeared.

The result was an interactive world map that visually showed where 
attack traffic was coming from in real time. This is a technique 
commonly used by SOC analysts to identify geographic patterns in 
attack traffic and prioritize responses based on origin.

<img width="1122" height="657" alt="Screenshot 2026-05-25 at 3 06 11 PM" src="https://github.com/user-attachments/assets/682223e9-907f-4f97-a344-fae613ab460e" />

## Results

| Location | Attempts |
|---|---|
| Monóver, Spain | 4,970 |
| Sweden | 9 |
| Taipei, Taiwan | 3 |
| Tokyo, Japan | 1 |

- **Total failed login attempts:** 4,983+
- **Countries that attacked:** 4 (Spain, Sweden, Taiwan, Japan)
- **Dominant attacker:** Monóver, Spain accounting for 99% of 
  all attack traffic
- **Time to first attack:** Within hours of VM being exposed


---

## Key Takeaways

- Exposed systems on the public internet are discovered and 
  attacked within hours by automated bots
- The overwhelming majority of attack traffic came from a 
  single location in Spain, suggesting a dedicated botnet 
  or automated scanning tool
- Attackers consistently targeted common usernames such as 
  Administrator and admin, highlighting why default 
  credentials are dangerous
- Microsoft Sentinel's workbook visualization made it easy 
  to identify geographic attack patterns at a glance
- This phase demonstrated exactly the kind of threat 
  activity SOC analysts monitor and respond to daily












