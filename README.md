# azure-soc-honeynet-lab
Azure SOC honeynet lab using Microsoft Sentinel (via Microsoft Defender XDR portal)

Overview:
I built a honeynet in Microsoft Azure to get hands-on experience 
with the tools and workflows that SOC analysts use daily. This 
project is broken into phases, documenting the full SOC lifecycle 
from initial exposure and detection through hardening and automated 
incident response.

---

Phase 1 — Exposure & Detection

What I Did:
I deployed a Windows VM in Azure and intentionally exposed it to the 
public internet by disabling the Windows Firewall and opening all 
inbound NSG (Network Security Group) rules to allow traffic from 
any source (0.0.0.0/0). This turned the VM into a honeynet designed 
to attract real-world attackers.

To visualize attack origins, I created a watchlist in Microsoft 
Sentinel containing IP network ranges mapped to their geographic 
locations including city, country, latitude, and longitude. This 
geolocation data was sourced from Josh Madakor's cybersecurity lab 
resources.

Using KQL (Kusto Query Language) in Log Analytics Workspace, I 
queried the incoming security event logs to isolate failed login 
attempts (Event ID 4625) and then figured out where in the world each attacker was located using data from the watchlist. I then built a custom workbook in Microsoft Sentinel 
to display this data as an interactive world map, visually showing 
where attack traffic was originating from in real time.

The Results:
- Collected [X] failed login attempts within [X] hours
- Primary attacker: Monóver, Spain — 4,970+ attempts
- Secondary attacker: Taipei, Taiwan
- VM was discovered by automated bots within hours of exposure

Attack Map:
[INSERT FINAL MAP SCREENSHOT HERE]
