# Phase IV — Arcology Compression, Tension and Stability

**Nexus Earth • Working study • Passive 6 km tower**

Carry the wider 24-tube frame forward as a candidate. Retain the original 24-tube layout as a control. The 16-tube baseline falls below its own modeled operating load in the global calculation. No occupied height is established here.

## 1. Gravity and elastic shortening

Use [[Phase III — Arcology Mass and Gravity Loads]] and [[INF-STD-001B — Cerametal Composite Materials Standard]]. CM-500 tubes have 10 m outer and 9 m inner diameters. Net area is 14.923 m² per tube. A 50 m square core contributes 60 m² of vertical material. Common axial strain assigns load in proportion to area at E = 450 GPa.

|Tubes|Belt spacing|Weight, GN|Mean base stress, MPa|Elastic shortening, m|Global multiplier at full coupling|At 75% stiffness|
|---:|---:|---:|---:|---:|---:|---:|
|16|120 m|260.32|871|4.66|0.969|0.727|
|16|60 m|262.02|877|4.70|0.960|0.720|
|24|120 m|285.80|683|3.73|1.243|0.932|
|24|60 m|287.50|688|3.76|1.233|0.925|
|24 wider|60 m|288.60|690|3.78|1.608|1.206|

Shortening integrates P(z)/(EA) over height under the full operating inventory applied to the completed frame. Construction sequencing, creep, temperature and unequal shortening between core and façade remain open. For the original 24-tube, 60 m case the core carries 41.25 GN and each tube about 10.26 GN at grade. These forces accumulate over the full height. They are not the load transferred into each individual belt.

## 2. Tube buckling and wall behavior

The ideal pin-ended Euler stress is π²E(I/A)/L², with I/A = 11.3125 m². Effective length L depends on actual restraint in each direction.

|Effective length|Euler stress|Ratio to 688 MPa|
|---:|---:|---:|
|60 m|13.96 GPa|20.3|
|120 m|3.49 GPa|5.07|
|180 m|1.55 GPa|2.25|
|240 m|0.872 GPa|1.27|

The 60 m ideal result exceeds CM-500’s 6 GPa ultimate compression. The preliminary residential material screen is 1.5 GPa. At 688 MPa the ideal equal-load buckling length is about 270 m. At 877 MPa it is about 239 m. Thus a 240 m unsupported run is already marginal for 16 tubes. A belt can only shorten this length if it restrains sideways motion relative to a stable frame.

The tube diameter-to-wall ratio is 20. A thin-shell estimate would be unreliable for this thick section. At the 24-tube mean stress the net section must retain at least 6.84 m² to carry 10.26 GN at 1.5 GPa in uniform compression. This area check cannot resolve wall ovalization, openings, collar indentation or local instability. Model a full joint bay with measured imperfections and actual cutouts before reducing the wall.

## 3. Diagonal tension, compression and joints

Phase III assigned each CM-400 diagonal 0.60 m² of material. For this test assume a circular 2 m outside diameter with approximately 101 mm wall, pinned ends and no support at the X crossing. E = 350 GPa. With a material factor of four, tension reaches its screen at 300 MN and compression at 600 MN. Euler buckling limits the long compression diagonals earlier.

|Base bay|Approximate diagonal length|Ideal compression buckling|Tension screen|
|---|---:|---:|---:|
|16 tubes, 60 m wide|67.1 m|208 MN|300 MN|
|24 tubes, 40 m wide|50.0 m|375 MN|300 MN|
|24 wider, 46 m wide|54.9 m|311 MN|300 MN|

Use a 30 m rise and neglect the small taper within one bay. For an illustrative 100 MN horizontal panel shear, two equally engaged diagonals in the 40 m bay each see 62.5 MN axial force and 37.5 MN vertical component at the node. With one active diagonal those demands double. This is a test input pending wind loads. The wider frame loses about 17% of the individual compression diagonal’s ideal buckling resistance. Check both wind directions, load reversal, connection eccentricity and whether the crossing can supply real lateral restraint.

The Smart Structural Joint System requires separate through-column, diagonal attachment and belt transfer checks. The 8% mass allowance supplies no joint rating. Full connection stiffness and strength data are still missing.

## 4. Whole-tower calculation

A multiplier of 1.0 means the idealized tower reaches elastic instability at the modeled gravity load. This ratio is independent of the factor of four applied to material strength. A result just above 1.0 provides little tolerance for modeling uncertainty.

Treat the tower as a fixed-base cantilever. Distribute frame mass uniformly by height and the remaining mass in proportion to local floor area. This approximates the location of belts, equipment, water and gardens. Ignore direct bending stiffness of belt and diagonal material. Assume they enforce a fraction η of the fully coupled bending stiffness. The 75% case is a sensitivity test, not a measured property. Belt spacing changes mass only in this model. The table cannot rank actual belt performance.

For height fraction x, the building width is 300 − 180x and the original column square side is s = 240 − 144x in meters. Place equal bays around all faces with corners counted once. Approximate the core as a thin square perimeter. About either principal axis use

$$I(x)=A_t[11.3125n+Σ y_i(x)^2]+60(50^2)/6.$$

Here y is each tube’s distance from the neutral axis, n is tube count and A_t is tube area. Solve the minimum elastic energy ratio over rotation profiles θ fixed at zero at grade and free at the top.

$$λ=\min \frac{\int_0^H ηEI(z)(θ')^2 dz}{\int_0^H P(z)θ^2 dz}.$$

For reproduction, divide the height into equal cells of length h. At cell centers sum all weight above plus half local weight for P. Use adjacent-center rotation differences, mean interface EI and half-cell distance to the fixed base. Solve the smallest generalized eigenvalue with diagonal weights P times h. Increasing from 200 to 800 cells changed each full-coupling multiplier by less than 0.0001. This checks numerical resolution only.

## 5. Wider candidate and damage sensitivity

Move the perimeter square to s = 276 − 168x. Tube centerlines sit 12 m from the façade at grade and 6 m at the crown. The 5 m radius leaves just 1 m at the crown before collars and cladding. Check architectural clearances. Keep the exterior envelope and floor inventory unchanged.

Recalculating inclined tubes, diagonals, belts, outriggers and nodes gives 10.186 Mt of frame and 30.341 Mt total, up 115,665 t. At 60 m belt spacing the original needs approximately 81.1% of ideal stiffness to reach λ = 1. The wider frame needs 62.2%. At 50% both fall short, with multipliers of 0.616 and 0.804.

For sudden support loss, first examine the static redistribution demand. Removing one original base tube while retaining all weight raises the 24-tube mean from 688 to 713 MPa under perfect redistribution. If only two neighbors share its former force equally, each reaches about 1,031 MPa. If one takes all of it, that tube reaches 1,375 MPa. These are alternative static scenarios. A corner loss also introduces eccentric loading. Dynamic amplification, failed connections and collapse propagation require a separate transient model.

## 6. Decision for Phase V

Keep both 24-tube geometries for altitude-dependent atmospheric loads. Prioritize the wider arrangement with 60 m belts. Obtain brace and joint stiffness, core openings, foundation rotation and credible storm profiles before selecting a height. The model omits shear flexibility as a separate mode, torsion, lateral forcing, material nonlinearity and soil interaction. These results are fictional engineering comparisons.

[MIT OpenCourseWare — Elastic Buckling of Long Slender Columns](https://ocw.mit.edu/courses/2-002-mechanics-and-materials-ii-spring-2004/9aebe9fc6669d928aa716a5033cc9c9f_lab_1_s04.pdf)
