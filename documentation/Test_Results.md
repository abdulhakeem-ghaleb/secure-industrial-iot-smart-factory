# Test results and evidence

## Release scope

The approved V26 baseline is a presentation-layout revision of V25. The runtime tests described below were reported or manually observed in the Packet Tracer sessions; historical V25 tests are not represented as new V26 tests. The V26 baseline file checksum was verified on the owner's PC.

| Test | Evidence | Status |
| --- | --- | --- |
| Topology structural preservation | V26 report: 52 devices, 24 wired links, unchanged endpoints/configuration/programs | Reported PASS |
| IoT registration | [Device list](../screenshots/security/07_iot_registration.webp) | Six visible online |
| Router static routing | [R-AA routing table](../screenshots/security/13_routing_table_R-AA.png) and ARP output in test session | Observed |
| Registry access | [Operator ping](../screenshots/security/10_firewall_segmentation_test.webp): 4/4 replies to 10.40.20.10 | PASS |
| Restricted endpoint | Same screenshot: 0/4 replies to 10.40.20.21 | No reply; ACL evidence separate |
| ASA policy | [ACL configuration/counters](../screenshots/security/11_firewall_acl_validation.png), [DMZ return policy](../screenshots/security/11b_firewall_default_deny.png) | Observed |
| Local logs server connectivity | Operator ping 10.40.10.10: 4/4 replies, console result | PASS |
| V25 manual acknowledgment and reset | [Acknowledgment](../screenshots/runtime-tests/01_trip_acknowledged.webp), [reset](../screenshots/runtime-tests/02_manual_reset.webp) | Historical PASS |
| V25 workflow | [Receiving](../screenshots/runtime-tests/03_receiving_batch_8.webp), [QC](../screenshots/runtime-tests/05_quality_pass_batch_4.webp), [loading](../screenshots/runtime-tests/07_loading_batch_5.webp) | Historical serial logs and dashboard evidence |
| V25 emergency latch | [Latch](../screenshots/runtime-tests/10_emergency_latch.webp) | Historical evidence |
| Router syslog configuration | [show logging](../screenshots/security/12_syslog_configuration.png) | Configured |
| Syslog ACL candidate | [Separate candidate](../screenshots/syslog-test/14_firewall_syslog_acl_verified.png): UDP/514 rule hitcnt=1 | Match verified; not released |
| Central log reception | Server table remained empty | Not verified |

A restarted conveyor showed Units=0 despite an earlier serial log of Completed 1; cumulative unit retention was not established. The project is a simulation, not a production deployment.
