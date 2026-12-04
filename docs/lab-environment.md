# Lab Environment

## Platform

The lab was built in EVE-NG using three FortiGate virtual appliances and four Linux endpoints, as shown in the captured topology.

The FortiGate dashboard capture identifies the running version as **FortiOS 7.0.12 build 0523**.

## Captured Interfaces

The interface capture shows, among other entries:

| Interface | Alias / role | Address |
|---|---|---|
| port2 | To_Linux2 | 192.168.60.1/24 |
| port3 | TO_LINUX3 | 192.168.52.1/24 |
| port1 | Uplink | 192.168.8.130/24 |
| port4 | Uplink | 192.168.8.132/24 |

These values are transcribed from the captured configuration. Refer to the original screenshots when checking the state of an individual node.

## Routing Observations

The routing capture includes a dynamic default route through 192.168.8.2 on port1, another default route through 192.168.8.2 on port4, and routes for 192.168.4.0/24 and 192.168.6.0/24 through the interface shown as `from1To1`.

## Connectivity Evidence

Linux ping captures show replies from 192.168.52.2 and 192.168.6.2. These results support basic reachability for the tested paths; they do not establish application-layer security or end-to-end availability for every segment.

## Scope Notes

- The topology and values describe the captured lab, not a production network.
- FortiGuard server availability was not established during the captured session.
- IPsec and HA are not claimed as validated features in this repository.
