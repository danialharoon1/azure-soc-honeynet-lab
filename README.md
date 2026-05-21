# Azure SOC Honeynet Lab

## Overview
Built a honeynet in Microsoft Azure to get hands-on experience 
with tools and workflows SOC analysts use daily. This project 
documents the full SOC lifecycle from detection through hardening 
and automated incident response.

## Tools Used
- Microsoft Azure (VM, NSG)
- Log Analytics Workspace
- Microsoft Sentinel (SIEM)
- Microsoft Defender for Cloud (EDR)
- Sentinel Playbooks (SOAR)
- KQL (Kusto Query Language)

## Project Phases
| Phase | Description | Status |
|---|---|---|
| [Phase 1 - Detection](./phase-1/) | Exposed VM, collected real attack data | ✅ Complete |
| [Phase 2 - Hardening](./phase-2/) | Hardened VM, reduced attack surface | 🔄 In Progress |
| [Phase 3 - Automation](./phase-3/) | Built automated alert and response playbooks | ⏳ Coming Soon |

## Results Summary
- 5000+ real world brute force attempts captured
- Attacks originated from [X] countries
- Reduced attack surface by [X]% after hardening
- Automated incident response using Sentinel Playbooks
