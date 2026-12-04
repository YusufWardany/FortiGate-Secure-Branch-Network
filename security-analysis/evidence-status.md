# Evidence Status Matrix

| Control / capability | Evidence captured | Public claim |
|---|---|---|
| EVE-NG topology | 3 FortiGate nodes and 4 Linux endpoints visible | Topology captured |
| FortiOS version | Dashboard shows 7.0.12 build 0523 | Version identified from dashboard |
| Interfaces and routes | GUI and CLI configuration captures | Configuration captured |
| Firewall policies | Policy-table captures | Configuration captured |
| Forward Traffic | HTTPS denied; DNS allowed in displayed records | Firewall log review completed for captured entries |
| Static Web Filter | Profile entries plus blocked Bing request | Tested local static URL filter |
| IPS | Sensor configuration; Server signature action set to Block, packet logging disabled | Configuration only; no IPS event demonstrated |
| Antivirus | Profile configuration | Configuration only; no successful AV test demonstrated |
| Connectivity | Ping replies from 192.168.52.2 and 192.168.6.2 | Tested paths reachable at capture time |
| Authentication | Login challenge page | Successful authentication not demonstrated |
| IPsec VPN | Older capture used DES/MD5 and Aggressive Mode | Excluded; not claimed |
| HA | Captures not tied clearly to the main topology | Not claimed |
| FortiGuard | Dashboard shows servers unavailable | FortiGuard-backed services not claimed |
| SIEM / Wazuh | No ingestion evidence | Not integrated / not claimed |

## Publishing Rule

Treat a configuration page as proof that a setting was configured—not proof that the control successfully detected or blocked a test. State the test method and observed outcome separately.
