# Phase III — Arcology Mass and Gravity Loads

**Nexus Earth • Unity City • Working engineering study**

Carry the 24-column frame with 60 m belts into Phase IV alongside the 16-column alternative. At equal belt spacing the larger frame adds 2.68 million tonnes and reduces average compression by about 22%. The choice remains open pending stability and lateral load checks.

## Geometry and scope

The 6,000 m study tower tapers linearly from a 300 m square to a 120 m square over 1,000 modules of 6 m. This is a test case beyond the current Diplomatic District designs. Gravity is 9.512 m/s² with no gravitic relief. All masses use metric tonnes. Results cover the above-ground tower through the roof. Foundation, basement, external bridges and construction loads are excluded.

The continuous floor estimate is 1,000 × (300² + 300 × 120 + 120²)/3 = 46.80 million m². Reserve 15% for shafts, frame penetrations, atria and multi-height voids. The remaining 39.78 million m² represents built decks including corridors and plant floors. It is not rentable area.

## Four gravity cases

|Tubes|Belt interval|Frame, Mt|Permanent, Mt¹|Operating total, Mt|Weight, GN|Mean stress, GPa|Tubes alone, GPa|
|---:|---:|---:|---:|---:|---:|---:|---:|
|16|120 m|7.213|24.628|27.368|260.32|0.871|1.090|
|16|60 m|7.392|24.807|27.547|262.02|0.877|1.097|
|24|120 m|9.891|27.306|30.046|285.80|0.683|0.798|
|24|60 m|10.070|27.485|30.225|287.50|0.688|0.803|

¹ Permanent mass includes the frame. Add 2.740 Mt of inventory, people, mobile equipment and stored water once. Water is a separate operating inventory that can persist for long periods. The occupancy estimate does not represent a prescribed maximum live load.

Mean stress divides total gravity force by combined net CM-500 tube and core area, assuming uniform axial stress and neglecting small tube inclinations. The final column assigns the entire weight to the perimeter as a sensitivity check. Neither division predicts actual load sharing. For 24 tubes and 60 m belts, the nominal pressure averaged over 90,000 m² is 3.19 MPa before foundation weight. Local reactions depend on the foundation system.

## Mass ledger • 60 m belts

|Component|16 tubes, t|24 tubes, t|
|---|---:|---:|
|Perimeter tubes|4,727,937|7,091,893|
|Core|1,188,000|1,188,000|
|X diagonals|598,855|714,635|
|Belts and outriggers|329,472|329,472|
|Nodes and collars|547,541|745,920|
|Floor decks and secondary trusses|10,143,900|10,143,900|
|Fixed finishes and partitions|2,983,500|2,983,500|
|Utilities, lifts and mechanical equipment|2,585,700|2,585,700|
|Façade and roof|379,123|379,123|
|Saturated planting beds and vegetation|1,292,850|1,292,850|
|Empty tanks and fixed plant supports|30,000|30,000|
|People and personal effects|22,000|22,000|
|Movable furnishings and inventory|2,187,900|2,187,900|
|Service water including reserves|350,000|350,000|
|Pools and ornamental water|120,000|120,000|
|Mobile equipment and vehicles|60,000|60,000|
|**Total**|**27,546,778**|**30,224,893**|

Component rounding can change sums by one tonne.

## Reproducing the frame

Use [[INF-STD-001B — Cerametal Composite Materials Standard]] and [[Phase II — Structural Geometry and Triangulation]]. The member sizes below are study assumptions. Net material area excludes hollow space.

- CM-500 at 3.3 t/m³. Each tube has 10 m outside diameter, 9 m inside diameter and 14.923 m² of material. The 50 m square core contains 60 m² of vertical material throughout its height.
- At elevation z in meters, the perimeter tube centerlines form a square of side s = 240 − 0.024z. Place four or six equal bays per side, counting each corner once. Bay widths run from 60 to 24 m or 40 to 16 m respectively. Sum true inclined tube lengths.
- CM-400 at 3 t/m³. Each perimeter bay has two diagonals every 30 m vertically, each with 0.60 m² net area. Sum the straight distances between opposite bay corners at adjacent elevations. The wider bays explain why 16 tubes require fewer diagonals but still consume substantial brace mass.
- At each belt elevation above grade through the roof, add a ring of length 4s at 0.80 m² plus eight outriggers of length (s − 50)/2 at 1.20 m² each. These represent equivalent total truss material. Add 8% of the four frame components for nodes and collars. Secondary floor framing is separate.
- A 30 m diagonal panel and a 60 m belt have different roles. Neither automatically establishes the effective buckling length of a tube.

## Operating assumptions

Per square meter of built deck, allow 255 kg for decks and secondary trusses, 75 kg for partitions and finishes, 65 kg for utilities and equipment, and 55 kg for movable contents. Add saturated planting beds at 650 kg/m² over 5% of decks. Cladding and roof skin use 75 kg/m² across four sloping faces and the crown. Fixed tank supports and empty tanks add 30,000 t.

Allow 200,000 residents plus 20,000 visitors and commuting staff simultaneously at 100 kg each including carried effects. Mobile equipment adds 60,000 t. Service and reserve water occupies 350,000 m³ and pools another 120,000 m³ at 1 t/m³. Moisture in planting beds is already included. These quantities are scenario inputs awaiting district and utility schedules.

## Testing the earlier 35.10 Mt estimate

That estimate used 750 kg/m² across the full geometric floor area. The 24-tube, 60 m case uses 646 kg/m² on that basis, or 760 kg/m² of built deck. The difference of 4.875 Mt is an estimating allowance, with no claim of structural reserve.

|Independent change from baseline|Mass change|Revised total|
|---|---:|---:|
|50,000 additional people with carried effects only|+0.005 Mt|30.230 Mt|
|Double planted area at unchanged depth|+1.293 Mt|31.518 Mt|
|Add 100 kg/m² of deck construction|+3.978 Mt|34.203 Mt|
|Add 150 kg/m² of deck construction|+5.967 Mt|36.192 Mt|
|Add 100 kg/m² and double planted area|+5.271 Mt|35.496 Mt|

An extra 122.55 kg/m² over all built decks exhausts the estimate. An illustrative additional distributed live load of 1 kPa over every built deck would add 39.78 GN, equivalent to 4.18 Mt under Caelion gravity. Apply actual occupancy loads by zone and remove overlapping inventory first.

## Phase IV handoff

Start with member stiffness and effective restraint in both directions. Check local tube wall buckling, diagonal compression, core interaction, joint flexibility, differential shortening and global second-order response. Separate concentrated reservoirs and gardens from typical residential floors. The 1.5 GPa residential material screen alone cannot establish the tower’s height limit.
