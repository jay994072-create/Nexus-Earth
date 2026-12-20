# Commercial Megacenter — Reinforcement zoning and corner trusses

Unity City · Caelion · Working design  
Companion to [[Megacenter-Load-Transfer]] and [[Megacenter-Supercolumn-Assembly]]

**Recommendation.** Keep the 300 m grid and the four-tube assemblies. Use regional planning for fabrication and inspection, then size each shared link for the more demanding direction of transfer. At each of the 32 tier corners, reserve two independent three-bay trusses, one along each exterior face. Preserve the full 300 m terraces and flat summit. The trusses run along the faces inside the structural envelope.

![Reinforcement map and corner section](Corner-Study.png)

## What changed

The earlier model spread transfer cerametal mass evenly over all active nodes. This revision places half the mass of each new member at each end, then recomputes demands until the rounded sizes stop changing. Original frame mass remains evenly shared within each tier. The deck load remains tributary. Changing only the allocation revises the earlier design's qualifying count from 1,288 to 1,240 at twice the interrupted reaction. The 48 additional shortfalls reflect local weight concentration. The earlier result is reproducible under its original assumption.

| Design | Modeled mass, million tonnes | Qualifying positions at 2× | Corner cases with net uplift at 2.2× |
|---|---:|---:|---:|
| Prior tier schedule, revised allocation | 494.710 | 1,240 | No corner path |
| Three regions, two bays | 473.004 | 1,320 | 0 |
| Individual links, two bays | 421.189 | 1,320 | 20 |
| Individual links, three bays | 420.858 | 1,320 | 0 |

The recommended option saves 73.852 million tonnes (14.93% of the earlier modeled building mass). Its corner trusses account for 1.950 million tonnes. The 0.331 million tonne difference between the two individual-link options is small compared with unmodeled detailing. Choose three bays for the reduced anchor demand. A stricter 20% axial allowance above 2× increases the three-bay result to 431.528 million tonnes.

## Planning regions and fabrication

Number axes from 01 to 19. At tier t define r = 10 − t and d as the larger absolute axis offset from 10. The core extends through d ≤ floor(r/3). Intermediate positions extend to d < r outside the core. The perimeter lies at d = r. Treat the four corners separately. The regional option assigns the highest required size within each region to its nodes. The individual option rounds member areas upward in 0.5 m² increments for standardized bundles. Each shared link takes the larger demand from the ends that use it. An edge transfers along its face only.

| Tier | Central load GN | Link area range m² | Corner gravity GN | Anchor compression remaining at 2×, GN |
|---|---:|---:|---:|---:|
| 1 | 29.352 | 3–18.5 | 2.271 | 1.260 |
| 2 | 25.210 | 3–16 | 2.298 | 1.258 |
| 3 | 21.316 | 3–13.5 | 2.061 | 1.177 |
| 4 | 17.867 | 3–11.5 | 2.217 | 1.268 |
| 5 | 14.444 | 3.5–9 | 2.365 | 1.390 |
| 6 | 11.097 | 3.5–7 | 2.440 | 1.504 |
| 7 | 7.747 | 4.5–5 | 2.848 | 1.883 |
| 8 | 4.119 | 3–5 | 3.376 | 2.360 |

Areas represent equivalent net material per diagonal or tie. The reduced total mass comes with greater central concentration. The Tier 1 center rises from 27.695 GN under the original allocation to 29.352 GN. Revisit the central foundations. The peak receiving tube group averages 739.82 MPa at 2× against a preliminary 1,000 MPa compression limit.

## Corner mechanics

Let P be the lost segment's gravity reaction, D the sensitivity multiplier and V = DP/2 the vertical load assigned to each face. A is the surviving roof collector above the lost support. B is the first support one bay inward. C is the far hold-down. D in the figure labels the roof joint above B. The truss height is 600 m.

| Backspan arrangement | Downward action at B | Upward action at C |
|---|---:|---:|
| C at 600 m | 2V | V |
| C at 900 m | 1.5V | 0.5V |

The longer arm halves uplift and reduces the near reaction by one quarter. At 2.2× the two-bay individual design produces net uplift at all four corners on Tiers 1–5, reaching 0.100 GN at Tier 2. The three-bay minimum residual compression is 1.074 GN. The connection still has to transmit uplift locally. No socket pullout capacity has been established.

For reproduction let d be the number of bays between B and C. The compression forces in AB, DB and BC are respectively V√5/2, V/d and V/2. Tensions in AD and DC are V/2 and V√(1+d²/4)/d. Size with CM-500 preliminary limits of 1 GN/m² compression and 0.5 GN/m² tension. Round the design arm load upward in 0.5 GN increments before converting to areas. The longer diagonal carries less tension, explaining the modest modeled mass decrease.

## Scope and next test

The 1,320 rows are separate losses of one 600 m segment. At 2×, a qualifying case has axial transfer capacity at least twice P, mean receiver stress within the material screen and no negative net anchor compression for corner cases. The 2.2× check adds 10% to the interrupted load only. The minimum axial capacity ratio to 2× is 1.1008. At 2.2× the resulting margin at the tightest link is under 0.1%. These are static equilibrium checks with no gravitic assistance. They establish neither dynamic survival nor a probability of success.

The model retains 9.055078 m/s², 175 km² of developed area, 650 kg/m², CM-500 density 3.3 t/m³, 100 tonnes per collar and an 8% connection allowance. Each ordinary link has two 670.82 m diagonal paths and a 300 m tie. All corner members are additional. The model omits detailed bracing, collector and hanger sizing, foundation upgrades, buckling, joint eccentricity, stiffness redistribution, wind, seismic and simultaneous failures. Permanent hold-down weight must be separated from movable loads before relying on the residual compression.

Prioritize Tier 8. Each face has only four full bays. Opposite three-bay trusses overlap across two bays, and a far anchor coincides with the opposite near support. Keep separate load paths in the layout and test loss of that shared support. At Tier 1 coordinate the southwest truss with park entrances and APM clearances before fixing the facade.

## Files

Run [study.py](study.py) with Python 3 to rebuild all six CSV files. [draw.py](draw.py) uses Matplotlib. The preferred registers are [local3Nodes.csv](local3Nodes.csv) and [local3Links.csv](local3Links.csv). The local2 and zones2 pairs give the alternatives. The ratio column divides axial capacity by 2P. Residual anchor compression is recorded at 2× and set to zero for noncorner cases.
