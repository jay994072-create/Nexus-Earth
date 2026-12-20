# Commercial Megacenter — Four-column support assembly

Unity City · Trade District · Caelion  
Proposed companion to [[Megacenter-Distributed-Matrix-Grid]] · Fictional engineering study

## Design decision

Keep 361 foundation positions and 1,444 tubes at grade for the next model. Retain the 10 m exterior diameter up the building. Vary the wall thickness inside that envelope. This keeps the same connection geometry at all eight tiers and leaves the park and transit reservations intact. Carry a uniform 500 mm option as a control until the lateral and damage studies are complete.

![Assembly plan and elevation](Megacenter-Assembly.png)

## Assembly layout

Relative to the grid intersection, place tube centers at (−18, −18), (+18, −18), (+18, +18) and (−18, +18) m. The four CM-500 tubes leave 26 m between facing surfaces and 7 m to the reservation boundary. A 14 m square protected service core leaves 6 m on either side to the planes through the tube axes. Reserve this space for inspection landings, separated utility branches and access to the joints. The core carries no modeled primary load.

At 60 m intervals, tie all four tubes together with a closed horizontal frame. Connect that frame to the matrix belts in both directions. Each face gets two CM-400 diagonals crossing a 36 × 60 m panel. Each diagonal measures 69.97 m between ideal nodes. The central crossing needs a restraint detail before it can count as a brace against buckling. A full-height assembly contains 80 modules and 640 diagonals. Keep access inside the braced faces and enter at belt landings.

Use annular collars to spread forces into the shell. Join tube sections through concentric bearing rings with separate tension and shear connectors. At 1,200 and 3,000 m use internal tapered transitions and inspect both sides of each joint. Place Smart Structural Joint System sensors around the collar to compare strain, slip, temperature and vibration across the four tubes. Keep the continuous compression path mechanically seated with power off.

Provide an inspection lift and a separately enclosed stair in the service core. Reserve removable landing panels for damper replacement and separate the two service risers. Use replaceable dampers between the belt frame and local secondary structures. Allow thermal travel in secondary attachments. Keep primary compression joints seated. No damping or gravitic relief is credited.

## Central assembly X10-Y10

The table gives cumulative force at each tier base for the proposed stepped walls. Each row includes all supported tiers above. The same wall schedule applies to every active node at that elevation.

| Tier | Elevation m | Wall mm | Bore m | Assembly GN | Mean compression MPa |
|---|---:|---:|---:|---:|---:|
| 8 | 4200–4800 | 300 | 9.4 | 3.762 | 102.88 |
| 7 | 3600–4200 | 300 | 9.4 | 6.821 | 186.54 |
| 6 | 3000–3600 | 300 | 9.4 | 9.390 | 256.78 |
| 5 | 2400–3000 | 400 | 9.2 | 11.745 | 243.39 |
| 4 | 1800–2400 | 400 | 9.2 | 13.910 | 288.27 |
| 3 | 1200–1800 | 400 | 9.2 | 15.890 | 329.28 |
| 2 | 600–1200 | 500 | 9.0 | 18.049 | 302.37 |
| 1 | 0–600 | 500 | 9.0 | 20.191 | 338.27 |

## Three alternatives

| Walls, bottom upward | Modeled building mass, million tonnes | Central base GN | Base MPa | Elastic shortening m |
|---|---:|---:|---:|---:|
| 500 mm throughout | 338.714 | 22.199 | 371.90 | 2.250 |
| 500 / 400 / 300 mm | 318.457 | 20.191 | 338.27 | 2.421 |
| 400 mm throughout | 306.436 | 20.427 | 423.32 | 2.587 |

The stepped design removes 20.257 million tonnes, about 6% of baseline mass. Uniform 400 mm saves another 12.021 million tonnes, mostly by thinning the many lower tubes. That also increases base stress and shortening. The stepped design keeps more section at the base and gives the lowest central base load of these three cases.

Shortening is the central stack’s estimated cumulative elastic compression at full modeled load. It assumes uniform load addition within each tier. Survey each belt as construction progresses and adjust erection elevations for differential shortening between adjacent stacks. A uniform 50 K increase would independently produce 0.60 m of free thermal growth over 4,800 m. Actual temperature profiles, creep and settlement remain open.

## Stability and damage checks

Apply the exceptional infrastructure factor of six from [[INF-STD-001B — Cerametal Composite Materials Standard]] as a project assumption. CM-500 ultimate compression of 6 GPa gives a 1,000 MPa preliminary material screen. The central base tube carries 5.048 GN on 14.923 m². The material screen alone says little about the stability of the entire assembly.

For a pin-ended tube, ideal Euler stress is π²E(D² + d²)/(16L²). At E = 450 GPa and 10/9 m diameters this gives approximately 13,956 MPa at 60 m, 872 MPa at 240 m and 218 MPa at 480 m. The first exceeds material strength and cannot be used as capacity. The last falls below normal base stress. Each belt needs a proven lateral path into the wider matrix. Analyze shell buckling, joint flexibility and global sway separately.

### Loss of one corner tube

Equal sharing among three tubes would give 451 MPa, but that assumption ignores moment balance. For a rigid cap under centered force with three remaining corner reactions and no external moment, the center lies on the diagonal between two survivors. Those two carry half each, about 10.096 GN or 677 MPa apiece. The third carries zero in that idealization. This is a static sensitivity case. Sudden loss and eccentric loading can be worse.

The key problem is getting load out of the interrupted tube. A 0.25 m² CM-400 tension diagonal at 2 GPa divided by six supplies only about 71.5 MN vertically at this slope. Two such ties provide about 143 MN versus 5,048 MN previously entering one tube. Ordinary face bracing alone cannot provide that bypass.

Reserve a separate transfer frame at each belt with deep trusses linking the four collars and paths into both neighboring matrix directions. At terrace edges the inward links and perimeter belt must replace missing outward paths. Size the frame against the lost reaction plus dynamic effects. Test an interior, edge and corner assembly with an interrupted segment before claiming redundancy. No credit or explicit additional mass for these transfer frames appears in the comparison.

## Foundation interface

Provide four 15 m flare positions on the 36 m square beneath each node. Tie them into a common raft. At the central node a single flare would see 28.6 MPa if it alone carried its tube load through its circular face. This is a demand illustration. Rock bearing, socket side resistance, independent pins and raft distribution need a combined model.

Follow [[Phase VII — Foundations, Geology and Seismic Resistance]] provisionally for 15 m nominal sockets extending 20–30 m into competent rock, independent internal pins and a 1 m smart foundation buffer. Resolve the 12 m versus 15 m socket discrepancy between INF-STD-002 and INF-STD-005 before detailing the seats. Verify clearances, pin layout, rockhead and settlement at each position. Give the buffer no active load relief in the power-loss case.

## Model scope and reproduction

Run [compare.py](compare.py) with Python 3. It recalculates frame mass for each option using Caelion gravity 9.055078 m/s², CM-500 at 3.3 t/m³, CM-400 at 3.0 t/m³, 8% joint allowance, and 175 km² of developed area at 650 kg/m². Frame mass is shared equally among active nodes. The central node receives a 300 × 300 m tributary share of each tier's developed load. Shortening sums mean tier force times length divided by combined axial rigidity.

The grid's original node register remains the uniform 500 mm baseline. New transfer frames, foundation mass, concentrated attractions, maintenance equipment, facade and service loads beyond the allowances remain unpriced in mass. Wind, seismic action and construction sequence can change the preferred option. The four-tube count remains a layout proposal pending those checks.
