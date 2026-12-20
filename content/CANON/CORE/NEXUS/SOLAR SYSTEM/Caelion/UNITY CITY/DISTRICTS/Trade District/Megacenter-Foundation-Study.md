# Commercial Megacenter — Foundation layout and buried channels

Unity City · Trade District · Working proposal  
Companion to [[Megacenter-Wind-Study]]

**Keep the load-bearing raft continuous across the 5.6 km square.** Divide construction, monitoring and servicing into 25 sectors. Maintain mechanical continuity at sector interfaces and use the Compact's local foundation buffers for damping. This choice follows TECH-CON-006. The numerical comparison below tests the tradeoff under vertical gravity loading alone.

## Foundation schedule

| Component | Proposed application |
|---|---|
| Matrix | 19 × 19 nodes at 300 m centers, exterior axes 100 m inside the facade |
| Primary cores | Four 10 m tubes at each node, 1,444 foundations if each tube receives its own seat |
| Flared seats | 15 m diameter on 36 m centers, 21 m clear between flares |
| Deep pins | 14 per core as a baseline, 56 per node and 20,216 total |
| Pin dimensions | Approximately 1 m diameter, 30–50 m into competent rock |
| Primary socket | 20–30 m penetration below rockhead |
| Smart buffer | 1 m magnetorheological elastomer under TECH-CON-006 |
| Joint equipment | Guide sleeves, bonded anchors, Smart Composite Foundation Interface, piezoelectric damping, instrumented collar |

One foundation per tube is a proposed mapping of the construction standard. Confirm whether all 1,444 tubes require identical assemblies before fixing procurement counts. Keep damping and recovered energy out of passive gravity capacity. Do not double-count the joint interface and smart buffer as independent isolation stages without a section drawing.

**Diameter conflict.** TECH-CON-003A and TECH-CON-003B specify 12 m sockets. TECH-CON-006 specifies 15 m. All three agree on the 15 m flare. Reserve the larger footprint for planning. A 15 m upper seat over a 12 m shaft is one possible reconciliation, pending a canon decision. No excavation quantities depend on this interpretation.

## Sectors and access

Use axis groups 01–04, 05–08, 09–11, 12–15 and 16–19 in both directions. Measured from the southwest building corner, sector boundaries lie at 0, 1,150, 2,350, 3,250, 4,450 and 5,600 m. The central nine nodes form a 900 m square service sector. The 25 sectors are unequal in area. The full-height 25-node summit group spans several sectors.

The inner passenger loop follows the 2,350 and 3,250 m lines in plan. Separate structural access and passenger circulation vertically. Reserve independent inspection routes from the maintenance cores. Protect sleeve access, utility isolation and freight tunnel clearances at the southwest park. Retain load paths through construction joints and coordinate tunnel crossings with the raft before committing to excavation.

## Rockhead and depth below original grade

| CAE-007 setting | Competent rock | Socket bottom | Pin toe |
|---|---:|---:|---:|
| Trade District interior | 20–65 m | 40–95 m | 50–115 m |
| Mapped buried channel | 60–130 m | 80–160 m | 90–180 m |

These are alternative envelopes. Both penetrations start at competent rock. They are not stacked. No parcel-specific channel is established. CAE-007 still mentions a 2.4 km base in a survey question. Use 5.6 km for this study. Map rockhead, joints, groundwater and hydraulic connections to the freight tunnels and park water systems across the full footprint. AST-007 and THA-007 are separate planetary records and supply no Unity City soil properties.

## Why raft mass matters

The wind-adjusted superstructure delivers 3,945.8 GN at 9.055078 m/s². Individual reactions span 2.36–30.57 GN before the raft. The center carries 30.25 GN. Across 31.36 km² the mean is 0.126 MPa. Each additional metre of solid-equivalent material at 3,000 kg/m³ adds 94.08 million tonnes and 0.0272 MPa.

The Phase VII trial of 5 m solid equivalent adds 470.40 million tonnes, exceeding the 435.76 million tonne building above. The modeled combination reaches 906.16 million tonnes, 8,205.3 GN and 0.262 MPa gross average. Actual structural depth remains open. These figures exclude socket and pin mass, excavation relief, buoyancy and additional basement infrastructure. Average pressure cannot establish local bearing capacity. Compare cellular and ribbed continuous rafts at equal stiffness before adopting a material budget.

## Vertical continuity test

[Source loads](RevisedNodes.csv) · [Python model](compare.py) · [Sensitivity results](Sensitivity.csv)

Run compare.py beside the CSV with NumPy and SciPy installed. The model distributes raft mass by tributary area. Each node has one vertical spring. Neighboring nodes exchange force in proportion to differential movement. Solve (K + BᵀCB)w = P where B takes adjacent differences, K contains ground stiffness and C contains connecting stiffness. The script checks total reactions against applied load for all 108 runs.

Use unit reference ground stiffness and link ratios 0.1, 1 and 10. Test north–south strips on axes 04, 08, 10 and 12 at 100%, 50% and 25% ground stiffness. Across sector boundaries retain 0%, 25% or 100% of normal link stiffness. The reported step is the maximum adjacent displacement difference divided by mean node load over reference ground stiffness. It is dimensionless. A disconnected interface represents a limiting comparison with no raft transfer across that line.

| Axis 08 at half stiffness, unit link ratio | Relative step | Peak ground reaction GN |
|---|---:|---:|
| Disconnected | 0.623 | 42.71 |
| Quarter coupling | 0.554 | 43.79 |
| Continuous | 0.477 | 45.03 |

Continuity reduces the worst step by 23.5% in this example while raising peak reaction by 5.4%. The continuous option gives the smallest step in 33 of 36 comparison groups, including repeated uniform-ground controls and mirrored locations. This count is not a probability. Concentrated reactions at channel margins deserve separate checks.

The spring model omits raft plate bending, true soil interaction, deep-pin stiffness, superstructure restraint, creep, lateral loads, dynamic isolation and failure. It cannot determine settlement in millimeters or seismic performance. The next useful comparison holds material quantity constant and varies raft section, using mapped rockhead and an explicit pin-to-buffer section.

## Drive references

- [TECH-CON-006 — Megastructure Foundation Standard.md](https://docs.google.com/document/d/1zcLF_SmCQo4JwbyhQHeUfz8QQlDHLmrC/edit)
- [TECH-CON-003A — Foundation Structural Joint System.md](https://docs.google.com/document/d/1eH6iLNVnKHjmqrY0g0KawMbuK25WJrhI/edit)
- [TECH-CON-003B — Deep Foundation Sub-Column System.md](https://docs.google.com/document/d/1aJHBLqGUj87KBSwywGWD1vR1CfHtmizw/edit)
- [CAE-007 — Geology and Tectonic Structure of Caelion.md](https://docs.google.com/document/d/1NxS7cwQ_54GKJ5dW9-vy3uCgCAMlBbFC/edit)
- [AST-007 — Geology and Tectonic Structure of Asteros.md](https://docs.google.com/document/d/1j4wSkTk9As54m2vi_TNDnuUZ5b0Cy_Y2/edit)
- [THA-007 — Geology and Tectonic Structure of Thalor.md](https://docs.google.com/document/d/1mnL75UU9fFJ-VBXhzXYSzdy3pTTiDeAe/edit)
