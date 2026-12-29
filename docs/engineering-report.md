# USB-C tether interface PCB engineering report

**Matthew Sakhno · Board design · June 2026**

## Design objective

I designed the schematic and layout in KiCad for a compact interface between the vehicle’s external USB-C tether and an onboard NVIDIA Jetson. The board needed to carry USB data and VBUS through a constrained space near thruster electronics. The design priorities were a direct differential path, local transient protection, and a continuous copper return plane.

## Signal path

```mermaid
flowchart LR
    Tether["USB-C tether receptacle"] --> ESD["USBLC6-2SC6 protection array"]
    ESD --> Choke["Common-mode choke"]
    Choke --> Jetson["JST-GH link to Jetson"]
```

| Design choice | Purpose |
| --- | --- |
| Flow-through USBLC6-2SC6 array | Clamp transients on the USB inputs while keeping the data route direct through the footprint |
| Common-mode choke | Address common-mode interference coupled from nearby equipment |
| 90 Ω nominal differential routing target | Keep the USB traces together along the board-level data route |
| Top-copper data path without layer transitions | Avoid introducing vias into the differential route between the receptacle and the JST-GH connector |
| VBUS routed on the bottom where it crosses the protection area | Leave room for the direct top-layer data path |
| 100 nF and 10 µF on VBUS and a continuous ground pour | Provide the published local decoupling arrangement and a return path across the board |

The 90 Ω figure is a layout target. Actual impedance depends on the fabricated stackup and trace geometry. The published figures show the topology, the routed copper and the board packaging. They provide the design evidence for this case.

## Validation plan

| Question | Planned check |
| --- | --- |
| Does the assembled board have the intended connectivity? | Inspect the assembly and verify continuity, polarity and the absence of shorts before power-up. |
| Is the power path suitable for the application? | Check VBUS at each side of the interface, then observe behavior with the representative load and tether. |
| Can the host enumerate a device through the assembly? | Connect the representative tether and verify enumeration and data transfer on the Jetson. |
| How does the link behave in the installed environment? | Continue with repeatable transfer checks as the thruster electronics are energized, and record any link errors or disconnects. |
| What impedance did fabrication achieve? | Review the stackup and impedance evidence from fabrication or use a suitable time-domain measurement if available. |

The repository records a board design. Bring-up, signal-integrity measurements, and in-vehicle validation are future work. The separate [powered underwater robot trials](https://matthewsakhno.com/engineering-a-modular-autonomous-underwater-vehicle/#pool-testing) cover the ROV system described in that case study.

## Published evidence

- [Case study and board render](https://matthewsakhno.com/auv-interface-pcb-with-differential-routing/)
- [Published schematic illustration](https://matthewsakhno.com/wp-content/uploads/2026/06/02-image1.webp)
- [Repository overview](../README.md)
