# FortiGate Secure Branch Network | Blue Team & SOC-Oriented Lab

<p align="center">
  <strong>A hands-on FortiGate network-security lab built in EVE-NG, with an evidence-led Blue Team workflow.</strong><br />
  Firewall policy validation • Traffic-log triage • Web-filter testing • Network troubleshooting
</p>

<p align="center">
  <img alt="FortiOS" src="https://img.shields.io/badge/FortiOS-7.0.12-red?style=for-the-badge" />
  <img alt="Virtual Lab" src="https://img.shields.io/badge/Virtual%20Lab-EVE--NG-blue?style=for-the-badge" />
  <img alt="Focus" src="https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20SOC-17365D?style=for-the-badge" />
  <img alt="Documentation" src="https://img.shields.io/badge/Documentation-Evidence%20Based-159D83?style=for-the-badge" />
</p>

## Project Overview

This project is a practical network-security lab built with FortiGate virtual firewalls and EVE-NG. It explores how network controls are configured and how their decisions can be reviewed from a Blue Team perspective.

The captured EVE-NG topology contains **three FortiGate nodes and four Linux endpoints** connected through the virtual network. The work covers interface configuration, routing, firewall policies, security-profile configuration, connectivity checks, and review of Forward Traffic logs.

The main emphasis is not only configuring the firewall, but also understanding the evidence it produces: which source generated traffic, where it was going, which service was used, what action the firewall recorded, and which policy handled it.

## Captured Lab Environment

| Component | Captured environment |
|---|---|
| Virtual lab | EVE-NG |
| Firewall nodes | 3 FortiGate virtual appliances |
| Endpoints | 4 Linux nodes |
| FortiOS | 7.0.12 build 0523, as shown in the captured dashboard |
| Network controls | Interfaces, static routes, firewall policies, NAT, and logging |
| Security controls | Static URL filtering; IPS and Antivirus profile configuration |
| Blue Team focus | Forward Traffic review, allow/deny analysis, control validation, and evidence-based reporting |

These values describe the captured lab state. They are not a claim that every FortiGate feature was licensed or fully operational.

## Blue Team & SOC-Oriented Work

This is a **SOC-oriented learning lab**, not a complete SOC platform or SIEM deployment.

### 1. Firewall Traffic-Log Triage

Forward Traffic logs were reviewed to distinguish allowed and denied activity and identify the fields needed for an initial investigation.

| Observed activity | Source | Destination / service | Recorded result | Initial interpretation |
|---|---|---|---|---|
| Outbound web traffic | `192.168.60.2` | Google-related destinations over HTTPS | `Deny: policy violation` | The firewall policy rejected the recorded HTTPS sessions |
| DNS requests | `192.168.60.2` | `192.168.8.2` over DNS | Allowed / byte counters shown | DNS traffic was permitted by the displayed policy |

The captured entries show repeated HTTPS denials and permitted DNS traffic. This is a **policy-enforcement observation**, not proof that the destination was malicious and not evidence of an IPS signature detection.

### 2. Web-Filter Validation

A Web Filter profile named `forbidden` contains enabled static URL-filter entries for `www.youtube.com`, `www.bing.com`, and `fast.com`, with the action set to **Block**.

A browser test for `http://www.bing.com/` shows the request being blocked. The result identifies the URL source as `Local URLfilter Block`. This demonstrates the local static URL-filter rule, not FortiGuard category-based filtering.

### 3. Firewall Policy & Routing Review

The captured configuration includes firewall policies, NAT settings, attached security profiles, and static/dynamic routing entries. These settings provide context for investigating the observed traffic outcomes: which rule and route explain the recorded action?

### 4. IPS & Antivirus Profile Review

The lab includes IPS sensor and Antivirus profile configuration. These are documented as **configuration evidence only**. The captured IPS sensor shows a Server signature action set to Block, while packet logging is disabled.

The FortiGate dashboard captured during the lab reports that it could not connect to FortiGuard servers, and the service indicators do not establish that FortiGuard-backed inspection was operational. Therefore, this repository does **not** claim a successful live IPS detection or Antivirus test.

### 5. Connectivity & Access Control

The captured Linux ping tests show replies from `192.168.52.2` and `192.168.6.2`. The interface and administrator-profile configuration also document network settings and a custom administrative permission profile.

## Blue Team Investigation Workflow

1. **Review** Forward Traffic log entries.
2. **Triage** the source, destination, service, action, and policy identifier.
3. **Correlate** the observation with the configured firewall policy and route.
4. **Validate** the relevant control using a controlled lab request.
5. **Document** the result, limitations, and recommended follow-up.

Detailed findings and evidence limitations are documented in `security-analysis/`.

## Evidence & Validation Status

| Area | Evidence available in the captured lab | Status represented here |
|---|---|---|
| EVE-NG topology | Topology capture | Captured |
| Interfaces and routing | Configuration captures | Configuration captured |
| Firewall policies | Policy-table captures | Configuration captured |
| Forward Traffic | Allow and deny entries | Log evidence captured and reviewed |
| Web Filter | Static URL profile and blocked `bing.com` request | Test outcome captured |
| IPS | Sensor configuration | Configuration only; no IPS event demonstrated |
| Antivirus | Profile configuration | Configuration only; no successful AV test demonstrated |
| Linux connectivity | Ping replies | Connectivity evidence captured |
| User authentication | Authentication challenge page only | Successful authenticated session not demonstrated |
| IPsec VPN | No modern validated tunnel evidence | Not claimed as implemented |
| SIEM / Wazuh | No log-ingestion evidence | Not integrated / not claimed |

## Known Limitations

- The FortiGate dashboard captured during the lab reports **FortiGuard connectivity unavailable** and **FortiGate Cloud not supported**. Licensed cloud/category services are therefore not presented as operational.
- The IPS screenshot proves sensor configuration, not successful IPS detection. Packet logging is disabled in the captured sensor.
- The authentication screenshot shows a login challenge, not a successful authentication test.
- An older IPsec capture used legacy cryptographic settings and is intentionally excluded from the public evidence set. A modern VPN configuration and successful tunnel test would be required before documenting IPsec as validated.
- HA screenshots are not included in the core evidence set because their relationship to the main topology has not been established.
- No Wazuh, SIEM, or complete SOC platform integration is claimed.

## Repository Structure

```text
FortiGate-Secure-Branch-Network/
├── README.md
├── screenshots/
│   └── README.md
├── security-analysis/
│   ├── traffic-log-review.md
│   ├── web-filter-validation.md
│   └── evidence-status.md
├── docs/
│   └── lab-environment.md
└── linkedin/
    └── POST_DRAFT.md
```

> The prepared screenshot gallery is retained in the companion update pack. The binary image files are not yet present in this branch, so this README intentionally avoids broken image embeds. The gallery can be added without changing the evidence descriptions above.

## Security & Lab Disclaimer

- This is an educational virtual lab. Testing is limited to systems and traffic under the project team's control.
- Internal IP addresses shown in the evidence belong to the documented lab environment.
- Passwords, VPN pre-shared keys, private keys, tokens, serial numbers, and account lists must never be published.
- The public evidence set must distinguish configuration screenshots from successful test outcomes.

## Author

**Yusuf Yasser**  
Blue Team | Incident Response | Security Operations

<p align="center"><strong>Configure • Validate • Investigate • Document</strong></p>
