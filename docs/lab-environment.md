# Lab Environment and Network Notes

## Captured environment

- Virtualization and network lab: EVE-NG
- Firewall appliances: three FortiGate virtual appliances
- Endpoints: four Linux nodes
- FortiOS shown in the dashboard: v7.0.12 build 0523

The published topology screenshot is the source of truth for the displayed node count and layout. It shows three FortiGate nodes and four Linux endpoints connected through the EVE-NG virtual network.

## Interface and route evidence

The interface screenshot records these addresses:

| Interface | Address |
|---|---|
| `To_Linux2 (port2)` | `192.168.60.1/24` |
| `TO_LINUX3 (port3)` | `192.168.52.1/24` |
| `port1` | `192.168.8.130/24` |
| `port4` | `192.168.8.132/24` |

The route screenshot shows default routes via `192.168.8.2` on port1 and port4, plus routes for `192.168.4.0/24` and `192.168.6.0/24` through `from1To1`.

## Scope

The README describes the actual captured three-firewall / four-endpoint environment. It does not claim a production topology, high-availability validation, or a complete SOC/SIEM implementation.
