# Commercial Megacenter — Storm loading and damaged supports

Unity City · Caelion · Preliminary design study  
Companion to [[Megacenter-Corner-Reinforcement]], [[Phase VI — Wind Loading, Resonance, Sway and Torsion]] and [[Caelion Gravity Correction Addendum — Phases I–V]]

**Decision.** Carry a 435.76 million tonne wind-adjusted option into the next structural model. Preserve the eight terraces and 900 m corner trusses. Investigate intermediate perimeter connections alongside the corners. The lowest axial margin occurs on a Tier 3 edge.

![Diagonal storm](Storm-Profile.png)

## Wind comparisons

Start with the 431.528 million tonne three-bay option with 20% additional gravity-transfer allowance. All displacement and period estimates below apply to that version. Assume a fixed foundation, elastic behavior and no gravitic or active stabilization.

| Speed profile, m/s | Face shear GN | Diagonal shear GN | Face moment TN·m | Diagonal moment TN·m | Face / diagonal summit drift m |
|---|---:|---:|---:|---:|---:|
| 20 | 4.49 | 6.34 | 7.69 | 10.88 | 0.045 / 0.064 |
| 35 | 13.74 | 19.43 | 23.57 | 33.33 | 0.138 / 0.195 |
| 50 | 28.03 | 39.64 | 48.09 | 68.01 | 0.281 / 0.397 |
| 70 | 54.94 | 77.70 | 94.26 | 133.31 | 0.551 / 0.779 |
| 20 rising linearly to 70 | 17.94 | 25.38 | 45.68 | 64.60 | 0.344 / 0.487 |
| Elevated peak of 70 | 11.40 | 16.12 | 31.13 | 44.03 | 0.214 / 0.303 |

The rising profile produces more sway than uniform 50 m/s even with lower total force. A larger fraction of its force acts on the narrower, more flexible upper structure. Uniform 70 m/s is a severe comparison case without an assigned return period.

Use grade at sea level, 108 kPa, 288.15 K, 9.055078 m/s² gravity, R = 287.05 and 6.5 K/km cooling. Dry density falls from 1.306 to 0.840 kg/m³ at 4,800 m. Integrate 80 midpoint strips 60 m high. Elevated wind follows 20 + 50 exp(−((z−3500)/750)²). Strip drag equals 0.5ρV² × 1.2 × tier width × (cos θ + sin θ) × 60. Angles run from face normal to 45°. The 41.4% diagonal increase follows directly from projected width with fixed drag coefficient. A diagonal coefficient below 0.849 would reverse the ranking against 1.2 face-on. Real coefficients and wake interaction remain unknown.

## Terrace exposure

| Tier | Mean density kg/m³ | Diagonal force GN | Local pressure proxy kPa | Corner reserve at 2× |
|---|---:|---:|---:|---:|
| 1 | 1.272 | 17.77 | 6.38 | 6.8% |
| 2 | 1.207 | 15.05 | 6.06 | 7.2% |
| 3 | 1.144 | 12.55 | 5.74 | 16.2% |
| 4 | 1.083 | 10.27 | 5.44 | 11.8% |
| 5 | 1.025 | 8.18 | 5.15 | 6.9% |
| 6 | 0.969 | 6.29 | 4.87 | 5.9% |
| 7 | 0.916 | 4.57 | 4.60 | 11.4% |
| 8 | 0.865 | 3.02 | 4.35 | 24.5% |

At 70 m/s the local proxy uses twice the highest strip dynamic pressure in each tier. It illustrates sensitivity to local suction or stagnation. No turbulence field was simulated. A local 20% speed increase multiplies pressure by 1.44. Wind striking the next riser could descend into the promenade while separated flow crosses the outer lip. Reserve recessed access at corners and compare porous screens, rounded parapets and segmented conservatories before fixing terminal locations. Prioritize the southwest park entrances and Tier 6 corner galleries. Do not infer pedestrian comfort or dome loads from bulk drag.

## Sway, twist and damping

The 80-level model combines bending of continuous tube groups with shear from both diagonal bundles on each active link. Use E = 450 GPa, full axial participation, rigid tier sections and evenly distributed tier mass lumped at upper belt levels. Static loads split between adjacent levels. Each layer uses one tenth the tier height. Bending compliance integrates lever-arm products divided by EI. Tier shear stiffness sums 2EA(300/L)²/L over links parallel to motion with L = 670.82 m. Torsional stiffness sums both directions weighted by squared plan lever arms. Assume uniform square mass distribution for rotational inertia. The eigenvalues of mass-weighted compliance give ideal periods.

The first lateral period is 9.17 s and the first torsional period 7.33 s. Symmetric loading through the center produces zero yaw torque. A deliberate 5% tier-width drag offset in one rotational direction produces 16.25 TN·m base torque and 64 mm of summit corner arc at 70 m/s diagonal. That arc is separate from translation. Halving all effective stiffness doubles steady displacement to 1.56 m and increases the lateral period to 12.97 s.

For a free first-mode oscillation, time to 10% amplitude is ln(10) times period divided by 2π times damping ratio. At 1%, 3% and 5% damping the lateral response takes about 336, 112 and 67 seconds. Test replaceable belt dampers against both modes. Damping does not remove steady drift. Gust spectra, vortex coupling, occupant acceleration, foundation rocking, buckling and gravity-induced second-order effects remain unmodeled.

## Storm plus one interrupted support

At each tier base distribute direct overturning moment among equal-stiffness supports in proportion to distance from the neutral axis. The compressed diagonal increment at offsets x,y is M(|x|+|y|)/(√2 Σx²). Choose the worst diagonal direction separately at each position. These 1,320 independent tests retain the intact section's moment distribution and amplify the lost reaction, including its wind increment. They approximate the transfer demand immediately following loss. They do not solve the damaged frame's new lateral equilibrium.

All 1,320 transfer paths cover twice the estimated reaction. Tier 3 X03-Y06 and symmetric positions have only 2.90% axial reserve. At 2.2×, 104 positions fall short. The lowest corner reserve at 2× is 5.9% on Tier 6. For three-bay trusses, conservatively subtract 1.5 times the corner wind increment from the previous 2× anchor residual to allow both increased uplift and reduced hold-down. The lowest residual is 0.466 GN. Local connection tension still requires verification.

Resizing each link and corner for 1.2 × twice the wind-adjusted reaction, iterating added weight to convergence, gives 435.756 million tonnes. The minimum axial capacity ratio relative to doubled demand becomes 1.2006. All 1,320 transfer paths clear 2.2× in this screen. This does not verify simultaneous use of the same diagonals for lateral shear and vertical bypass. The next analysis should combine those forces, remove the failed members from the stiffness model and resolve the overlapping summit trusses.

## Reproduction

Use Python 3.11+ with NumPy, SciPy and Matplotlib. Run schedule.py, wind.py, repair.py and chart.py in that order. Storms.csv contains 24 profile and bearing cases, Tiers.csv has 192 tier rows, and Damage.csv contains the original option's diagonal damage envelope. local3 and Revised registers describe the two schedules. The ratio and receiver columns inside the schedule registers are gravity-only values. Use repair.py output for the wind-adjusted minimum ratios. All assumptions are working proposals for the fictional Compact.
