# FortiGate Secure Branch Network | Blue Team & SOC-Oriented Lab

<p align="center">
  <strong>A hands-on FortiGate network-security lab built in EVE-NG, with an evidence-led Blue Team workflow.</strong><br/>
  Firewall policy review • Traffic-log triage • Web-filter validation • Network troubleshooting
</p>

<p align="center">
  <img alt="FortiOS 7.0.12" src="https://img.shields.io/badge/FortiOS-7.0.12-red?style=for-the-badge"/>
  <img alt="EVE-NG" src="https://img.shields.io/badge/Virtual%20Lab-EVE--NG-blue?style=for-the-badge"/>
  <img alt="Blue Team" src="https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20SOC-17365D?style=for-the-badge"/>
  <img alt="Evidence Based" src="https://img.shields.io/badge/Documentation-Evidence%20Based-159D83?style=for-the-badge"/>
</p>

<p align="center">
  <img src="screenshots/overview.svg" alt="Project overview summarizing the EVE-NG topology, traffic review, and local URL filter test" width="100%"/>
</p>

## Project Overview

This project is a practical network-security lab built with **FortiGate virtual firewalls and EVE-NG**. It explores how network controls are configured and how firewall decisions can be reviewed from a Blue Team perspective.

The captured EVE-NG topology contains **three FortiGate nodes and four Linux endpoints**. The captured dashboard shows **FortiOS 7.0.12 build 0523**.

The main emphasis is not only configuring the firewall, but also understanding the evidence it produces: which source generated traffic, where it was going, which service was used, what action the firewall recorded, and which policy handled it.

## Lab Environment

| Component | Captured environment |
|---|---|
| Virtual lab | EVE-NG |
| Firewall nodes | 3 FortiGate virtual appliances |
| Endpoints | 4 Linux nodes |
| FortiOS | 7.0.12 build 0523, as shown in the dashboard |
| Network controls | Interfaces, routing, firewall policies, NAT, and logging |
| Security controls | Static URL filtering; IPS and Antivirus profile configuration |
| Blue Team focus | Forward Traffic review, allow/deny analysis, control validation, and evidence-based reporting |

## Network Architecture

<p align="center">
  <img src="screenshots/topology/eve-ng-topology.jpg" alt="Captured EVE-NG topology with FortiGate firewalls and Linux endpoints" width="100%"/>
</p>

The topology screenshot is an original lab capture. The overview graphic is a designed summary, not a replacement for the topology evidence.

## Blue Team & SOC-Oriented Work

This is a **SOC-oriented learning lab**, not a full SOC platform or SIEM deployment.

### 1. Firewall Traffic-Log Triage

Forward Traffic entries were reviewed to distinguish allowed and denied activity.

| Observed activity | Source | Destination / service | Recorded result |
|---|---|---|---|
| Outbound web traffic | `192.168.60.2` | Multiple Google-related destinations over HTTPS | `Deny: policy violation` |
| DNS requests | `192.168.60.2` | `192.168.8.2` over DNS | Allowed; byte counters shown on some entries |

The captured entries show HTTPS denials and permitted DNS traffic. This is a **policy-enforcement observation**. It does not prove that the destination was malicious and is not evidence of an IPS signature detection.

<p align="center">
  <img src="screenshots/logs/traffic-analysis-summary.svg" alt="Visual summary of the observed HTTPS denied and DNS allowed log decisions" width="100%"/>
</p>

The graphic above is an authored summary of the reviewed entries, **not a raw FortiGate log screenshot**. The original Forward Traffic capture is shown below. The detailed written review is in [traffic-log-review.md](security-analysis/traffic-log-review.md).

<p align="center">
  <img src="screenshots/logs/forward-traffic-logs.jpg" alt="Original FortiGate Forward Traffic log capture used for the review" width="100%"/>
</p>

### 2. Web-Filter Validation

A Web Filter profile named `forbidden` contains enabled static URL-filter entries for `www.youtube.com`, `www.bing.com`, and `fast.com`, with the action set to **Block**.

The browser test shows a request to `http://www.bing.com/` being blocked. The result page identifies the source as `Local URLfilter Block`.

<p align="center">
  <img src="screenshots/security/web-filter-blocked-result.jpg" alt="Original browser evidence showing Bing blocked by the local URL filter" width="100%"/>
</p>

This validates the tested local static URL-filter rule. It should not be described as a FortiGuard category-based block.

### 3. Security-Profile Review

The lab work also included reviewing firewall policy settings and IPS / Antivirus profile configurations. The available IPS view shows the Server signature action set to Block, while packet logging is disabled. These are **configuration observations only**.

The dashboard reported that FortiGuard servers were unavailable and FortiGate Cloud was not supported. Therefore, this repository does **not** claim a successful live IPS detection, Antivirus test, FortiGuard-backed inspection, or cloud logging.

## Blue Team Investigation Workflow

1. **Review** the Forward Traffic entries.
2. **Triage** source, destination, service, action, and policy identifier.
3. **Correlate** the observation with firewall policy and routing configuration.
4. **Validate** a relevant control with a controlled lab request.
5. **Document** the result, limitations, and follow-up actions.

## Evidence Status

| Area | Evidence | Status |
|---|---|---|
| EVE-NG topology | Original topology screenshot | Captured |
| Forward Traffic | Original log screenshot and authored allow / deny summary | Reviewed; the summary is not the raw log screenshot |
| Web Filter | Original blocked-page screenshot | Test outcome captured |
| IPS | Sensor configuration reviewed | Configuration only; no IPS event demonstrated |
| Antivirus | Profile configuration reviewed | Configuration only; no successful AV test demonstrated |
| FortiGuard / Cloud | Dashboard indicators | FortiGuard unavailable; FortiGate Cloud shown as Not Supported |
| SIEM / Wazuh | No ingestion evidence | Not integrated / not claimed |
| IPsec VPN | Legacy configuration excluded | No modern validated tunnel claimed |

## Known Lab Limitations

- FortiGuard connectivity was unavailable in the captured dashboard. FortiGuard-backed services are not presented as operational.
- The IPS screenshot proves sensor configuration, not successful IPS detection. Packet logging is disabled in the captured sensor.
- The Antivirus screenshot is configuration evidence only; no successful Antivirus test is shown.
- An older IPsec capture used legacy cryptographic settings and is intentionally excluded from the public gallery.
- HA screenshots were excluded from the core gallery because their relationship to the main topology was not established.
- No Wazuh, SIEM, automated alerting, or complete SOC platform integration is claimed.

## Repository Structure

```text
FortiGate-Secure-Branch-Network/
├── README.md
├── screenshots/
│   ├── overview.svg
│   ├── topology/
│   │   └── eve-ng-topology.jpg
│   ├── logs/
│   │   ├── forward-traffic-logs.jpg
│   │   └── traffic-analysis-summary.svg
│   └── security/
│       └── web-filter-blocked-result.jpg
├── security-analysis/
│   ├── traffic-log-review.md
│   ├── web-filter-validation.md
│   └── evidence-status.md
├── docs/
│   └── lab-environment.md
└── linkedin/
    └── POST_DRAFT.md
```

## Security & Lab Disclaimer

- This is an educational virtual lab. Testing is limited to systems and traffic under the project team's control.
- Internal IP addresses shown are part of the documented lab environment.
- Passwords, VPN pre-shared keys, private keys, tokens, serial numbers, and account lists must never be published.
- Published screenshots are reviewed for visible account identifiers and serial details.

## Author

**Yusuf Yasser**  
Blue Team | Incident Response | Security Operations

<p align="center"><strong>Configure • Validate • Investigate • Document</strong></p>
