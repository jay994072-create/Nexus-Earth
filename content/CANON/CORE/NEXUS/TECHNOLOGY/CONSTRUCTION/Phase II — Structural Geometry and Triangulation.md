# Phase II — Structural Geometry and Triangulation

**Working study for Nexus Earth.** No height limit has been adopted. All cases use passive support at 9.512 m/s² with CM-500 density 3,300 kg/m³ and elastic modulus 450 GPa.

## 1. A freestanding 10 m column

For a uniform fixed-base, free-top cantilever carrying only distributed self-weight, Greenhill’s elastic critical height is

$$H_{cr} = [7.83735 E(I/A)/(ρg)]^{1/3}.$$

Here I measures resistance to bending about a centroidal axis and A is material area. For concentric circular sections, I/A = (D² + d²)/16 with outer and inner diameters D and d. A numerical check integrated the rotation equation u″ + λxu = 0 from free tip x = 0 to base x = 1 with u(0) = 1, u′(0) = 0 and u(1) = 0. The first root was 7.83735.

|Section|Area, m²|Mass, t/m|I/A, m²|Critical height|
|---|---:|---:|---:|---:|
|Solid 10 m|78.54|259.18|6.25|889 m|
|10 m tube, 0.5 m wall|14.92|49.24|11.3125|1,083 m|
|Solid of equal mass to tube, 4.36 m diameter|14.92|49.24|1.1875|511 m|

The tube retains 34.39% of the full solid section’s bending stiffness at 19% of its mass. Under identical applied end loads the solid 10 m section resists more bending. The tube wins on self-weight efficiency. At 3 km the uniform column’s base compression from weight alone is only 94.17 MPa, yet both 10 m cantilevers would already have lost stability. Retire the earlier 3 km standalone estimate.

## 2. Lateral restraint

For a straight pin-ended segment under constant axial force, ideal Euler stress equals π²E(I/A)/L². L is the distance between effective lateral restraints in the buckling direction. Values above material limits are mathematical extrapolations.

|Levels at 6 m|L|Solid, GPa|Tube, GPa|
|---:|---:|---:|---:|
|10|60 m|7.71|13.96|
|20|120 m|1.93|3.49|
|30|180 m|0.86|1.55|
|40|240 m|0.48|0.87|

Halving the interval quadruples the ideal buckling load. The CM-500 residential material screen is 1.5 GPa. A 180 m tube segment has little separation between that screen and ideal buckling. Explore 60 and 120 m bays first. Actual restraint stiffness, imperfections, local shell buckling and combined loading remain open.

## 3. Eight configurations

|Form|Mechanism and next check|
|---|---|
|Solid cylinder|Baseline for absolute stiffness and weight|
|Hollow cylinder|Moves material outward. Check wall instability|
|Internally braced cylinder|Rings and diagonals restrain distortion. Include their mass and verify shell interaction|
|Triangular lattice column|Three longitudinal chords linked by diagonals. Check individual chord buckling between nodes|
|Tetrahedral frame|Braces in three dimensions. Check joint flexibility and torsion|
|Diagrid tube|Perimeter diagonals carry shear and overturning. Resolve axial forces at each node|
|Coupled mega-columns|Outriggers transfer core rotation into opposite column forces. Check shear transfer and shortening|
|Pyramidal space frame|Wide lower tiers increase leverage. Check horizontal thrust and load transfer at setbacks|

## 4. Across a 300 m arcology

Compare four identical tubes at the corners of a square. With perfect coupling and negligible connector mass, the parallel-axis theorem gives I/A = 11.3125 + (s/2)² about either principal axis, where s is center spacing. At 30 m spacing this gives 236.31 m². At 240 m it gives 14,411.31 m², about 61 times as much geometric bending stiffness per unit chord area. Real connections and flexible diagonals reduce composite action. For the same overturning moment, the axial force couple M/s drops eightfold.

### Gravity cross-check

Four tubes at the base offer 59.69 m² of material. At 1.5 GPa they carry 89.54 GN in ideal uniform compression. The earlier 6 km model assumes 333.9 GN all-in. If these tubes alone carry it, the arithmetic minimum is 15 tubes before buckling, wind or unequal loading. Fifteen full-height tubes alone would weigh 4.43 million tonnes. Reconcile that mass within the 35.1 million tonne budget before adding any separate frame allowance.

### Next model

Compare 16 and 24 perimeter tubes plus a load-sharing core, with 60 and 120 m restraint intervals. Keep the 300 m base, 120 m crown and 6 m module. Recalculate spacing as the tower tapers. Track floor loads separately from frame mass. For the Commercial Megacenter, model the 2.4 km square base and 3,480 m structural height independently.

No case yet establishes a safe occupied height. Wind profiles, dynamic response, gravity-induced amplification of sway, joints, foundations and loss of active systems remain unresolved.
