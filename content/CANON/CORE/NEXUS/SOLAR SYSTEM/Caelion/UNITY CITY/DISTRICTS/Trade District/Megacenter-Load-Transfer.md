# Commercial Megacenter — Structural Load Transfer Assembly

Unity City · Trade District · Caelion · Concept study  
Companion to [[Megacenter-Supercolumn-Assembly]] and [[Megacenter-Distributed-Matrix-Grid]]

## Decision

Keep the four-column assemblies. Develop a passive bypass across each 600 m tier and reserve the 60 m belt landings for local collection and restraint. Hold the proposed member sizes open. The heavier version clears a simple axial check at 1,288 of 1,320 node-tier positions, but the central margin is extremely small and all 32 corners require a separate mechanism.

![Loss of a central support](Transfer-Paths.png)

## How the load moves

1. Four annular collars at each 60 m belt connect the CM-500 tubes to a closed collector frame. Instruments track relative motion and strain. Keep the structural seats engaged without power.
2. At the tier roof, an independent collector must pick up the interrupted stack. Vertical hangers would have to collect intermediate belt loads if the whole 600 m segment disappeared. The model lumps those loads at the roof. Hangers and collectors still need sizing.
3. Cross each 300 m bay with two opposing 600 m rise compression paths. Each path represents a braced truss bundle, 670.82 m along its axis. Provide lateral restraint at 60 m rises and 30 m horizontal increments. Ordinary face lacing remains separate.
4. Tie the feet of opposite paths together across the lower belt. Route the tie around the vulnerable node so losing that node leaves the tie intact. A perimeter node uses only the pair parallel to its edge. At a corner neither opposing pair exists.
5. Carry reactions through adjacent assemblies to the foundations. This assumes intact neighbors, intact upper collectors and intact lower ties. Damage that removes those elements is outside the calculation.

## Weight and geometry

Use 9.055078 m/s², stepped 500/400/300 mm tube walls and the original 175 km² developed program. Assume CM-500 at 3.3 t/m³ with preliminary compression and tension limits of 1,000 and 500 MPa from [[INF-STD-001B — Cerametal Composite Materials Standard]] using a factor of six. No active support is credited.

Each of 2,448 adjacent node links adds two diagonal paths and one 300 m tie. Assign equal net area S to each of the three members for this comparison. Add 100 tonnes per collar at four tubes per 60 m level, then 8% for joints on the added system. This is an assumed allowance. It does not explicitly price the collector frames, hangers, restraint posts, corner frames or foundation upgrades.

| Alternative | Modeled mass, million tonnes | Central base GN | Central static bypass limit GN |
|---|---:|---:|---:|
| Previous stepped tubes | 318.457 | 20.191 | No dedicated bypass |
| Uniform S = 4 m² | 381.450 | 23.556 | 14.311 |
| Graded S by tier | 494.710 | 27.695 | 55.454 |

The graded system adds 176.253 million tonnes, about 55.3%. It sizes an entire tier for its most demanding case. It is a comparison case, not an optimized specification.

| Tier | S per path or tie, m² | Central load GN | Uniform qualifying positions at 2× | Graded qualifying positions at 2× |
|---|---:|---:|---:|---:|
| 1 | 15.5 | 27.695 | 132 / 361 | 357 / 361 |
| 2 | 13.5 | 23.957 | 116 / 289 | 285 / 289 |
| 3 | 11.5 | 20.413 | 100 / 225 | 221 / 225 |
| 4 | 10.0 | 17.257 | 84 / 169 | 165 / 169 |
| 5 | 8.0 | 14.074 | 68 / 121 | 117 / 121 |
| 6 | 6.5 | 10.910 | 52 / 81 | 77 / 81 |
| 7 | 4.5 | 7.690 | 36 / 49 | 45 / 49 |
| 8 | 4.5 | 4.183 | 9 / 25 | 21 / 25 |

A qualifying position meets the assumed axial member and average receiver stress limits for one isolated segment loss. These counts are not survival probabilities. Tier 8 keeps the same section as Tier 7 because its outer edge has only two paths.

## Five independent damage cases

Use the graded central Tier 1 assembly unless specified. Each tube initially carries 6.924 GN. Apply a multiplier D of 1, 1.5 or 2 to the interrupted reaction only. These are sensitivity tests, not calculated impact factors. No other load is doubled.

| Event | Result at D = 2 unless noted | Interpretation |
|---|---|---|
| One face diagonal removed | Seven of eight braces remain in that 60 m module. One face loses half its diagonal area. | Pure concentric gravity in the ideal tube model is unchanged. Lateral stiffness, compression buckling and reversal remain unresolved. |
| One corner tube lost | 13.847 GN diverted. Peak path vertical demand 3.877 GN. | Requires a collector that can pick up the missing tube and resist eccentric transfer. |
| Two adjacent tubes lost | 27.695 GN diverted. Peak path vertical demand 7.755 GN. | The surviving pair alone cannot balance the centered reaction. The collector must also transmit an eccentric moment of 498.5 GN·m at 2×. |
| All four tubes lost for one tier | 55.389 GN diverted against 55.454 GN ideal capacity. Peak neighboring mean stress 696 MPa. | Only about 0.12% axial headroom. A small load imbalance could exhaust it. |
| Gravitic stabilization offline during loss | All preceding runs already use zero relief. Loss of powered damping has no modeled static effect. | Sudden shutdown needs a motion model. A separate illustrative power-loss case below exceeds the limit. |

For partial loss route the interrupted share to the four neighbors while preserving the original reaction on each intact tube. The missing reaction acts at offsets of 18 m in one or both directions. With 300 m arms, opposing shares are 0.25 ± 18/600 along each eccentric axis. The peak share is 28%. Additional horizontal imbalance requires collector restraint. This assumed distribution is statically motivated and has no stiffness verification.

For full loss, each of four paths takes 6.924 GN vertically at D = 1 and 13.847 GN at D = 2. Axial compression equals vertical demand times √5/2. Tie tension equals half the vertical demand. At D = 2 each path demands 15.482 GN compression and 6.924 GN tie tension against respective limits of 15.5 and 7.75 GN. Losing one opposing pair leaves only 27.727 GN capacity.

**Power-loss sensitivity.** Suppose temporary gravitic relief had carried 10% of the full central reaction and disappeared abruptly. In a separate ideal undamped linear step model the restored 10% could peak at 20%, giving 110% of the passive reaction. Applying that envelope to the 2× transfer case gives 60.93 GN, above 55.45 GN. This combined stress test assumes coincident peaks. Actual coupling, timing and damping are unknown. Avoid relying on relief in the normal load path.

## Corners and unresolved risks

At X19-Y10 on Tier 1 the 3.639 GN reaction can use the north and south pair. At X19-Y19 both available neighbors lie inward. Positive vertical reactions there cannot balance the corner moment alone. Study an independent perimeter truss extending two bays down both faces with anchored backspans. Test uplift at the far supports and preserve the southwest park access routes. Do not count this proposal as capacity.

A full 4.8 km stack removal, simultaneous neighboring loss, collector rupture, torsion, wind, seismic motion, progressive failure, member buckling and foundation settlement require further analysis. The study tests one 600 m segment at a time. It does not establish collapse resistance.

## Reproduction

Run [model.py](model.py) in Python 3. It reproduces the stepped baseline, checks summed gravity reactions against mass, and writes [uniform results](Transfer-Checks.csv) and [graded results](Graded-Checks.csv). X and Y are grid indices. Blank stress fields indicate corners without an opposing pair. The model iterates graded areas in 0.5 m² increments with updated self-weight until each tier covers the larger of the central four-path and edge two-path demands at D = 2. Each row is an independent event. The optional [drawing script](plot.py) uses Matplotlib.
