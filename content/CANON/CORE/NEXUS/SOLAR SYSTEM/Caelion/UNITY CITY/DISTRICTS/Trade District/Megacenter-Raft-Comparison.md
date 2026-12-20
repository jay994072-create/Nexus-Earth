# Commercial Megacenter — Foundation section comparison

Unity City · Trade District · Preliminary fictional design  
Companion to [[Megacenter-Foundation-Study]] and [[Megacenter-Wind-Study]]

**Carry forward a continuous 60 m triangulated matrix using 3 m of solid-equivalent CM-400.** Keep a 30 m cellular section as the shallower alternative where excavation, groundwater or transit alignment dominates. The two sections require a transition study before any combination is adopted.

![Foundation comparison and one bay](Raft-Comparison.png)

## Section selection

Solid-equivalent thickness is total material volume divided by 31.36 km². A 60 m deep matrix with 3 m solid equivalent occupies 5% of its envelope with structural material. The remaining space includes inaccessible cells, inspection clearances, service routes and space crossed by braces.

| Section | Solid equivalent m | Raft Mt | Peak adjacent difference mm | Peak support GN |
|---|---:|---:|---:|---:|
| 5 m solid | 5 | 470.40 | 483 | 42.99 |
| 12 m ribbed | 5 | 470.40 | 439 | 44.20 |
| 30 m cellular | 5 | 470.40 | 312 | 47.28 |
| 60 m matrix | 5 | 470.40 | 213 | 48.90 |
| 30 m cellular | 3 | 282.24 | 322 | 40.98 |
| 60 m matrix | 3 | 282.24 | 238 | 42.59 |
| 60 m matrix | 2 | 188.16 | 260 | 39.18 |

The table uses an assumed 100 GN/m vertical spring at each node, halved on X08. Values illustrate relative response only. The largest adjacent difference is measured across one 300 m bay. No allowable settlement has been assigned.

At equal mass the deep matrix cuts the largest step by 56% compared with the solid raft, but its peak support force rises by 14%. Reducing its solid equivalent to 3 m saves 188.16 Mt at a 25 mm increase in this trial. The 2 m alternative saves another 94.08 Mt and lowers peak force. Keep it in consideration if local joint and buckling checks support the thinner section. The middle option retains more material for details while reducing differential movement.

The 3 m option and 435.756 Mt wind-adjusted structure total about 718.0 Mt before anchors, service equipment, water, excavation relief and buoyancy. Their gross mean pressure is approximately 0.207 MPa at 9.055078 m/s².

## One bay

Retain 361 primary node groups on a 300 m pitch. Run five nominal 60 m triangular panels between groups in both directions. Connect continuous upper and lower skins through inclined CM-400 members. Use the 25 sectors for access and construction management. Provide continuity through construction joints. Place bearing collars and isolated inspection spaces at the four CM-500 tube positions in each node.

| Depth below matrix top | Proposed reservation |
|---|---|
| 0–0.9 m | Upper structural skin |
| 0.9–24 m | Upper truss zone and collar access |
| 24–36 m | Two nominal 6 m service modules in selected cells between truss planes |
| 36–59.1 m | Lower truss zone, drainage and inspection access |
| 59.1–60 m | Lower structural skin |

Protect power, data and water routes in separate galleries. A through route at mid-depth encounters diagonal crossings at the truss planes. Reserve framed portals or move the route around the plane. Do not cut the X braces. Count occupied decks, extra framing, waterproofing and compartment walls separately in the next mass budget. No clear continuous 12 m gallery is assumed.

## Ground interface

Keep TECH-CON-006, TECH-CON-003A and TECH-CON-003B as the interface references. The 12 m versus 15 m socket discrepancy remains open. Preserve the 14-pin group assumption per primary tube pending joint detailing.

Depth and burial are separate decisions. With its top at grade a full 60 m matrix occupies 1.882 km³ below grade. It could cut 40 m into the shallowest Trade District rock or stop 70 m above competent rock in a deep buried channel. A 30 m section halves the gross below-grade envelope. At excavated rock seats re-establish competent rock at the formation level before adding the specified penetration. Never place an anchor toe inside the matrix by reusing an original-grade depth. Check potential groundwater uplift and perched water across channel margins. Compare placing part of the matrix inside Tier 1 against the park entrances, freight routes and established building datum.

## Reproducible comparison

[Loads](RevisedNodes.csv) · [Study script](model.py) · [189 cases](Raft-Tests.csv) · [Drawing script](section.py)

Run model.py then section.py in Python 3 with NumPy, SciPy and Matplotlib. The model uses a two-way beam grid with vertical translation and two rotations per node. Adjacent spans are 300 m. Tributary widths are 250 m on outside axes and 300 m elsewhere. Loads and raft weight are lumped at nodes. The grid has free boundary rotations and linear vertical springs. Reactions balance applied gravity in all runs.

Use CM-400 density 3,000 kg/m³ and E = 350 GPa from INF-STD-001B. Assume Poisson ratio 0.25. The solid case uses rectangular bending inertia and 5/6 shear correction. Hollow sections allocate 30% of volume to each skin and 20% to webs in each direction. Ribbed webs add bending inertia. Cellular webs contribute only effective shear rigidity EA/4 for an ideal 45° lattice. Timoshenko beam elements combine bending and shear flexibility. The fixed-end stiffness column is a diagnostic, not the assembled stiffness.

Each section tests X04, X08 and X10 with ground multipliers 1, 0.5 and 0.25 at reference support stiffnesses of 30, 100 and 300 GN/m. These are hypothetical assembly stiffnesses, not measured rock properties. The 27 cases include repeated uniform controls. The preferred matrix beats the 5 m solid and full-mass 30 m cellular designs on the adjacent-step measure in all 27 matched cases with ideal web action.

The ranking depends on usable brace stiffness. At half the preferred web rigidity the X08 step rises from 238 to 272 mm. At one quarter it reaches 313 mm, approximately equal to the full-mass 30 m raft at ideal rigidity. Test one complete 300 m bay with collars, braces, service portals and realistic connection flexibility before committing to depth. Local skin bending, buckling, torsion, pin interaction, construction stages, dynamic isolation, seismic behavior and site settlement remain unverified. This study covers static vertical loading only.
