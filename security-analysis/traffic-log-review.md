# FortiGate Forward Traffic Log Review

## Objective

Review the Forward Traffic entries and explain what can be concluded from the source, destination, service, action, and policy fields.

## Source screenshot

![Original Forward Traffic log capture](../screenshots/logs/forward-traffic-logs.jpg)

## Observations

The reviewed capture shows traffic from source `192.168.60.2`. Destination and application fields include Google-related hostnames over HTTPS and DNS traffic to `192.168.8.2`.

| Field | HTTPS entries | DNS entries |
|---|---|---|
| Source | `192.168.60.2` | `192.168.60.2` |
| Destination | Multiple Google-related destinations | `192.168.8.2` |
| Service | HTTPS | DNS |
| Recorded result | `Deny: policy violation` | Allowed; byte counters visible on some entries |
| Policy | `to port4 (3)` | `to port4 (3)` |

## Blue Team interpretation

- Repeated HTTPS sessions were recorded as denied because of a policy violation.
- DNS requests to the displayed resolver were allowed in the same captured policy context.
- Useful triage fields include source IP, destination, service, action / result, and policy identifier.
- These entries demonstrate firewall policy decisions. They do not establish malicious intent, identify malware, or prove an IPS signature match.

The visual in [traffic-analysis-summary.svg](../screenshots/logs/traffic-analysis-summary.svg) is an authored summary of these observations, **not the original FortiGate log screenshot**.

## Investigation follow-up

1. Review the referenced firewall policy and verify source, destination, services, action, NAT, attached profiles, and logging.
2. Compare the denied HTTPS sessions with expected endpoint access.
3. Repeat one controlled request after any authorized policy change.
4. Compare the resulting log entry with the original evidence.

This is manual traffic-log review. Automated SIEM correlation, alert enrichment, and Wazuh integration are not claimed.
