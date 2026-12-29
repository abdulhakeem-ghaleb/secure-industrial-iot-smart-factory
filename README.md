# Secure Industrial IoT Smart Factory

An educational **Cisco Packet Tracer 9** project combining industrial IoT workflows, network segmentation, firewall policies, and centralized safety monitoring.

**Author:** Abdulhakim Ghaleb Al-Qudsi (ط¹ط¨ط¯ط§ظ„ط­ظƒظٹظ… ط؛ط§ظ„ط¨ ط§ظ„ظ‚ط¯ط³ظٹ)  
**Release baseline:** V26 Professional Topology

## Overview

The simulated factory connects three industrial areas and an Industrial Safety & Security Operations Center (ISSOC). The V26 topology reorganizes the approved V25 baseline for clearer presentation. Reported structural validation preserved 52 devices, 24 wired links, link endpoints, network configuration, and automation programs.

![Industrial zones topology](screenshots/topology/01_industrial_topology.webp)

![ISSOC and firewall topology](screenshots/topology/02_security_architecture.webp)

## Architecture

| Area | Purpose | Network segments |
| --- | --- | --- |
| RMW â€” Raw Material Warehouse | Receive and stage materials | 192.168.1.0/24; 192.168.2.0/24 |
| AA â€” Automated Assembly | Conveyor and robot simulation | 192.168.3.0/24; 192.168.4.0/24 |
| FPW â€” Finished Product Warehouse | Quality inspection, order preparation and loading | 192.168.5.0/24; 192.168.6.0/24 |
| ISSOC | Safety monitoring and security boundary | Inside: 10.40.10.0/24; DMZ: 10.40.20.0/24 |

The ASA 5506-X separates Outside, Inside, and DMZ with explicit access-control policies. Industrial routers use static routes. The IoT registry (10.40.20.10) displays simulated sensor and safety states; the logs server is configured at 10.40.10.10.

### Features

- Network segmentation with ASA firewall and explicit ACLs.
- JavaScript-based IoT device state coordination.
- Simulated smoke, CO2, and heat alarms; heartbeat watchdog and latched emergency stop.
- Explicit acknowledgment, reset, and start controls.
- Batch workflow: receiving, assembly, inspection, order checking, loading and dispatch.
- IoT monitoring dashboard and simulated camera.
- Syslog configuration and separate diagnostic ACL test.

## Industrial zones

| Area | Topology detail |
| --- | --- |
| RMW | [Raw materials warehouse](screenshots/industrial-zones/03_rmw_warehouse.webp) |
| AA | [Automated assembly](screenshots/industrial-zones/04_automated_assembly.webp) |
| FPW | [Finished products warehouse](screenshots/industrial-zones/05_finished_products_warehouse.webp) |
| ISSOC | [Monitoring and security](screenshots/security/06_issoc_detail.webp) |

## Safety monitoring

![ISSOC IoT registration](screenshots/security/07_iot_registration.webp)

![Safety console and simulated camera](screenshots/security/09_emergency_safety_response.webp)

When an alarm, sensor heartbeat loss, or equipment fault occurs, the simulated controller latches Trip and blocks the belt. Restart requires clearing the source, acknowledging the safety console, resetting the belt and issuing an explicit Start.

## Runtime evidence and limitations

| Check | Observed result |
| --- | --- |
| V26 structural preservation | Reported PASS, 52 devices and 24 wired links |
| R-AA routing table / ARP | Static routes and ASA neighbor observed |
| Operator to IoT registry | 4/4 ICMP replies |
| Operator to 10.40.20.21 | 0/4 ICMP replies |
| Operator to logs server on local subnet | 4/4 ICMP replies |
| Emergency latching and manual reset | Historical V25 test evidence |
| Batch processing through dispatch | Historical V25 serial logs and dashboard evidence |
| UDP 514 ACL match | One match in a separate Syslog test candidate |
| Central Syslog receipt | Not verified |

See [test results](documentation/Test_Results.md) and [historical V25 screenshots](screenshots/runtime-tests/). The [separate Syslog test](screenshots/syslog-test/) is not part of the V26 release baseline. The absence of ICMP replies is not by itself proof of all firewall behavior.

## Open the simulation

1. Install Cisco Packet Tracer 9.
2. Obtain the reviewed V26 Packet Tracer artifact in the project directory.
3. Open `project/SmartFactory_V26_Professional_Topology.pkt` and switch to Realtime.
4. Observe the ISSOC monitoring dashboard. Follow the configured manual reset/start workflow before operating the simulation.

The project must be used only in an authorized, isolated educational environment. It is not a certified industrial safety system.

## Documentation

- [Arabic project report](documentation/Project_Report_AR.docx)
- [Test results and evidence](documentation/Test_Results.md)
- [Screenshot index](documentation/Screenshot_Index.md)

The report preserves the university cover layout and includes the academic project details. Private troubleshooting screenshots are excluded. Embedded simulation credentials are for educational use only.


