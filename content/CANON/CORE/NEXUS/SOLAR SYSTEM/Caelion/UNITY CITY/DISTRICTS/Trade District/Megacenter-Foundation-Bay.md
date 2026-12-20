# Commercial Megacenter — Interior foundation bay

Unity City · Trade District · Proposed reference module  
Companion to [[Megacenter-Raft-Comparison]] and [[Megacenter-Foundation-Study]]

**Retain the 60 m depth and test a 5 m hollow CM-400 diagonal.** Shift the service crossroads 18 m west and south of the center to pass beside the X intersections. The mass allowance closes on paper. Local skin spans, joint blocks and collar interfaces still need design.

![Plan and section](Bay-Layout.png)

## Grid and assembly

Use local coordinates from the southwest corner. The bay covers 300 × 300 m between four node centers. Depth runs down from the top of the matrix. Lower and upper skins each occupy 0.9 m. Subdivide the plan into 25 squares at 60 m pitch. At 0, 60, 120, 180, 240 and 300 m in both directions, run paired truss planes 3.5 m either side of each axis. Each X has one diagonal in each plane. The 7 m separation leaves 2 m between 5 m tubes at the apparent crossing. Give the crossing no restraint credit.

Six grid lines per direction, five panels per line and two diagonals per panel give 120 diagonal positions including the boundaries. Charge half of each outer line to this bay, leaving 100 equivalent members. Actual fabrication lengths depend on end fittings. Use 83.59 m centerline length over a 60 m run and 58.2 m rise for budgeting.

At both skins, bring intersecting braces into shared CM-500 joint blocks. Terminate straight tubes before the orthogonal tubes intersect. Provide bearing seats, tension connectors, accessible sensor and seal cartridges, and separate service conduits. Monitor axial strain, slip, temperature, water ingress and differential displacement. Treat the intersecting end regions as unresolved 3D joints. The drawing shows nominal axes.

## Material account

| Item | Basis | Tonnes per interior bay |
|---|---|---:|
| Two CM-400 skins | 162,000 m³ | 486,000 |
| CM-400 diagonal tubes | 100 equivalents, 10.014 m² each | 251,116 |
| CM-500 node and collar allowance | Trial allocation of 10,000 m³ | 33,000 |
| Remaining mass allowance | Secondary ribs, galleries, membranes, services and fittings | 39,884 |
| **Total target** | **9 t/m²** | **810,000** |

The last two rows allocate the 72,884 t balance and are not a measured bill of materials. Twelve CM-500 cubic metres displace the mass of 13.2 CM-400 cubic metres. The 3 m equivalent is a mass target. The four shared corners count as one complete node per interior bay. Deep pins, excavation and additional rock works remain outside the raft budget.

The 324 full bays cover 29.16 km² and account for 262.44 million tonnes. A 100 m exterior strip around the grid adds 2.20 km² including the four corners. Its provisional 19.80 million tonnes bring the total to 282.24 million tonnes. Design the edge strips separately.

## Member comparison

| Equal-area section | Bore m | Ideal pinned Euler stress MPa |
|---|---:|---:|
| Solid 3.571 m | 0 | 394 |
| Hollow 5 m | 3.500 | 1,151 |
| Hollow 6 m | 4.822 | 1,831 |

Euler stress uses π²E(D² + d²)/(16L²) at E = 350 GPa. The factor-six CM-400 material screens are 667 MPa compression and 333 MPa tension. The 5 m tube clears the ideal column comparison with a 0.75 m wall. The larger tube consumes another metre of crossing clearance without raising the material screen. Check local shell behavior, imperfections, welds, fatigue and the unsupported skin panels separately. Secondary support for the 0.9 m skins cannot be assumed to fit the allowance without a span calculation.

## Service crossroads

Reserve x = 127–137 m for north–south movement and y = 127–137 m for east–west movement. Both occupy depths 24–36 m. At a perpendicular truss, the nearest projected tube edge reaches depth 0.9 + 17 × 58.2/60 + 2.5 × 83.59/60 ≈ 20.88 m, leaving about 3.12 m vertically. The parallel truss at 123.5 m reaches 126 m, leaving just 1 m horizontally. These are gross clearances before liners, supports and movement allowances. Do not widen toward the parallel truss.

Use the upper 6 m module for dry electrical, control and inspection routes and the lower for isolated wet systems and drainage. Two 10 × 300 m corridors less their common square yield 5,900 m² per level, 11,800 m² gross. Frame the galleries independently of the tube walls. Isolate crossings with watertight closures. Provide staged sumps, redundant pumps, backflow protection and leak sensing between barriers. Verify uplift with pumps unavailable and route discharge away from park and transit excavations.

## Collar and foundation interface

At each shared corner retain the 60 m reservation with four tube axes at ±18 m. The 15 m flare radius envelope reaches 25.5 m from the node center. Keep access to all 14 guide sleeves per foundation core. TECH-CON-003, 003A, 003B and 006 govern the conceptual joint, independent pins, piezoelectric damping and 1 m smart buffer. Keep rigid utilities from bridging the isolation interface. Ensure the mechanical load path remains seated with power off. No damping benefit enters the static calculations. The 12 versus 15 m socket discrepancy remains open.

## Model check

[Study script](module.py) · [Loads](RevisedNodes.csv) · [108 scenarios](Panel-Tests.csv) · [Drawing script](draw.py)

Run module.py in Python 3 with NumPy and SciPy, then draw.py with Matplotlib. The previous two-way raft grillage is retained. Each direction receives 50 equivalent tubes per 90,000 m². The ideal lattice shear rigidity per metre is E × 50AL/90000 × (60 × 58.2/L²)² = 40.65 GN/m. The earlier ideal web allowance assumed 52.5 GN/m. Reduce the new value by a trial connection efficiency factor. This parameter represents total shear participation, not failure of an individual joint.

| Effective web participation | Largest adjacent step, mm | Largest shear per 300 m width, GN |
|---|---:|---:|
| 100% | 249 | 3.74 |
| 75% | 263 | 3.47 |
| 50% | 286 | 3.03 |
| 25% | 329 | 2.21 |

These cases use X08 at half the reference spring of 100 GN/m. The earlier 238 mm estimate increases to 249 mm at full participation and 263 mm at 75%. At 25% the 30 m full-mass raft's earlier 312 mm result is better. Falling transferred shear accompanies greater differential movement. None of these steps is an allowable limit or site prediction.

### Damage screening

For a 300 m width, ten effective diagonals intersect a transverse panel cut. Under equal sharing use σ = VL/(nA × 58.2), with n = 10, 9 or 8. Across the 108 tests the peak equivalent shear is 10.76 GN, giving 154, 171 and 193 MPa respectively. Loss of one end joint disabling a complete X is represented by n = 8. Removing an entire plane or losing both members at a shared node could affect multiple panels. These values assume the original shear remains and redistributes uniformly. They do not prove redundancy.

Separately, remove the modeled bay contribution from the four boundary strips at X08–09 and Y10–11 by reducing each 300 m strip to 150 m while retaining all gravity loads and support springs. At 75% participation the largest step rises from 263 to 290 mm and peak shear normalized to 300 m width rises from 3.47 to 5.19 GN. This approximates local loss of stiffness. It does not model debris, impact, loss of the corner supports or progressive collapse.

## Next decision

Develop one full-scale joint intersection and its tributary skin panel before standardizing the bay. Include the two orthogonal brace pairs, a collar variant, inspection clearance and a service support. Recalculate the remaining 39,884 t allowance and the actual connection stiffness. Asteros and Thalor require their own site and load cases.
