# Forward Traffic Log Review

## Scope

This note reviews the Forward Traffic evidence captured from the FortiGate lab. The aim is to document the observed firewall decisions and identify what the records do—and do not—prove.

## Observed Records

| Source | Destination / service | Recorded action | Interpretation |
|---|---|---|---|
| 192.168.60.2 | Google-related destinations over HTTPS | `Deny: policy violation` | The firewall denied the recorded HTTPS sessions under its policy decision |
| 192.168.60.2 | 192.168.8.2 over DNS | Allowed; byte counters visible | DNS traffic was allowed in the displayed log evidence |

## Analyst Notes

For an initial triage, preserve at least the source IP, destination, service or port, action, policy identifier, timestamp, and byte counters where available. Correlate the result with the matching firewall policy and route before drawing conclusions.

A deny action is not, on its own, proof of malicious intent. The logs do not establish that the destination was malicious, and they do not show an IPS signature match. The observed HTTPS result is documented as policy enforcement.

## Evidence Limitation

The records are a limited capture from a controlled virtual lab. They should not be generalized to all traffic or interpreted as a complete detection investigation. A stronger follow-up would capture the full session context, validate the responsible policy, and compare the result with endpoint-side or packet-capture evidence.
