# Secure Industrial IoT Smart Factory | V26 layout

**Final release.** The project owner confirmed the V25 save from 2026-12-29 at 19:39:27 local time as the runtime-tested baseline. The source file is Final_V25\Secure_Industrial_IoT_Smart_Factory_V25_candidate.pkt. Its SHA-256 is D16578DD05C828B0A56BE2382D3B3E1C9059AA00C889D689E195C63C01BDBCB5.

## Reading the topology

Follow receiving (green), assembly (blue) and dispatch (amber) from left to right. Each department has its own IoT and workstation subnet labels. The three routers form a horizontal row. Switches connect to the workstations below. The purple ISSOC areas separate inside management from the monitoring DMZ. The red ASA boundary aligns with the AA uplink. The gray facilities block holds rack power.

## Structural validation against the updated V25 save

| Check | Result |
| --- | --- |
| Device count and identity | 52 retained, including all engine data, names, IDs and serial numbers |
| Wired links | 24 retained, with identical endpoints, port order and cable metadata |
| Configuration | All addressing, interface, wireless, registration, routing, VLAN, ACL and ASA data unchanged |
| Automation | All source, rules, stored properties and device graphics unchanged |
| Layout geometry | Zero proper intersections between straight wired segments at serialized logical coordinates |
| Container integrity | Decoded output matched the edited XML byte for byte |

The comparison normalized only device logical X and Y, root logical notes and root logical rectangles in both XML trees. The remaining serialized trees matched exactly. This includes the physical workspace and device graphics dimensions. Geometry checks cannot establish Packet Tracer label placement, rendered cable paths or click behavior. No runtime or GUI acceptance test was performed.

## Capture a 1920 x 1080 image

1. Open the V26 PKT in Packet Tracer 9. Select Logical and Realtime. Close device dialogs and collapse the event list and other panels.
2. Maximize the canvas. Zoom out until the title, both outer edges and the lower security band fit. Center the layout with equal margins. Keep device names visible and hide port labels if crowded.
3. Inspect the smallest names, wireless indicators and tall equipment graphics. Check for clipping and label collisions. Keep account panels, CLI windows, file paths and desktop notifications outside the image.
4. Capture only the logical canvas. For native 1920 x 1080 detail, use a larger display or virtual desktop and crop to a 16:9 region at least 1920 pixels wide. Scale proportionally to 1920 x 1080 and save as PNG. On a smaller canvas, use padding to retain the full diagram.

For GitHub, review the PNG separately. The PKT retains the original operational data and should be reviewed for sensitive information before publishing.
