# Evidence Status Matrix

This matrix distinguishes configuration screenshots from observed test outcomes.

| Feature / activity | Evidence | Evidence level | Supported claim |
|---|---|---|---|
| EVE-NG topology | Original topology capture | Captured | Three FortiGate nodes and four Linux endpoints are shown |
| FortiOS version | Dashboard: v7.0.12 build 0523 | Captured | This version appeared on the captured appliance |
| Interfaces and routes | Supporting configuration captures reviewed | Configuration / state | Displayed interface addresses and routes were present |
| Firewall policies | Policy table capture reviewed | Configuration | Displayed policies, NAT, profiles, and logging settings were configured |
| Forward Traffic | HTTPS deny and DNS allow entries | Log evidence | Firewall policy outcomes were recorded and reviewed |
| Web Filter | Local static URL profile and blocked Bing page | Configuration + test | The tested URL was blocked by the local URL filter |
| IPS | IPS sensor view | Configuration only | Server signature action was set to Block; packet logging was disabled |
| Antivirus | Antivirus profile view | Configuration only | Profile configuration was reviewed; no successful AV test is shown |
| Linux connectivity | Ping replies | Test outcome | Replies were received from the displayed destinations |
| Authentication | Login challenge only | Incomplete | Successful authentication is not demonstrated |
| IPsec VPN | Legacy settings excluded | Not claimed | No modern validated tunnel is documented |
| HA | Separate screenshots excluded | Unconfirmed relation | Not represented as part of the main topology |
| SIEM / Wazuh | No integration evidence | Not implemented / not claimed | No SIEM ingestion or alerting is claimed |

## Visual-summary note

The repository's Forward Traffic graphic is an authored summary, not a raw FortiGate screenshot. The detailed narrative preserves the observed source, destination, service, and action values.

## Appliance service limitation

The dashboard reports `Unable to connect to FortiGuard servers` and FortiGate Cloud as `Not Supported`. The repository therefore does not claim FortiGuard-backed category services, cloud logging, or cloud analytics were operational.
