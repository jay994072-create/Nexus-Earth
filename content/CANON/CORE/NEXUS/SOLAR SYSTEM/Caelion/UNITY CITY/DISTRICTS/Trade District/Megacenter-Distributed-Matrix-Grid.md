# Commercial Megacenter — Distributed Matrix Grid

Unity City · Trade District · Caelion  
Working design for the 4,800 m Commercial Megacenter. All grid dimensions and material allocations below are proposals. The load model is a worldbuilding estimate.

## The terrace rule

Move inward one structural bay on all four sides every 600 m of rise. Each terrace closes the outer ring of nodes at a structural belt. Every surviving node continues straight down to its own foundation position. The 25 summit nodes occupy the same coordinates through all eight tiers.

![North-up plan](Megacenter-Matrix-Plan.png)

Use the southwest building corner as (0, 0) in metres. X increases east and Y north. The centered 6.6 km campus extends 500 m beyond each face. Axis number k sits at 100 + 300(k − 1) m. X10-Y10 is the building center at (2800, 2800). The same numbering applies on every tier.

| Tier | Width m | Axes on both sides | Nodes | End here | Full bays | Trial developed km² |
|---|---:|---|---:|---:|---:|---:|
| 1 | 5600 | 01–19 | 361 | 72 | 324 | 35 |
| 2 | 5000 | 02–18 | 289 | 64 | 256 | 29 |
| 3 | 4400 | 03–17 | 225 | 56 | 196 | 24 |
| 4 | 3800 | 04–16 | 169 | 48 | 144 | 23 |
| 5 | 3200 | 05–15 | 121 | 40 | 100 | 20 |
| 6 | 2600 | 06–14 | 81 | 32 | 64 | 19 |
| 7 | 2000 | 07–13 | 49 | 24 | 36 | 15 |
| 8 | 1400 | 08–12 | 25 | 25 | 16 | 10 |

![Tier plans to a common scale](Megacenter-Tier-Atlas.png)

## A typical bay

Reserve 60 × 60 m at each node for the primary structure, inspection and protected services. That leaves 240 m between adjacent reservations along an axis. The outermost axis sits 100 m inside the facade. Use secondary edge trusses and inclined struts to support that strip, leaving 70 m from the reservation to the facade. Detail the corners separately.

Divide each 300 m bay into ten 30 m planning modules per side. A 60 m vertical interval accommodates ten nominal 6 m levels. Across the eight tiers this produces 11,360 full planning cells excluding edge strips. Leave cells open for atriums or fill them selectively with independent building frames. A 900 m market hall can link three bays with the intervening supports incorporated into plazas.

## Triangulation and load paths

- **Node assembly.** Place four hollow CM-500 tubes at (±18, ±18) m from each node center. Each has 10 m outside diameter and a trial 0.5 m wall. The combined section is 19π m². Lace each of the four faces with a CM-400 X every 60 m. The base has 1,444 tubes and the summit has 100.
- **Horizontal belts.** Connect neighboring nodes along both axes every 60 m. Count the tier roof once. The 80 belt elevations contain 24,480 links. Local trusses, intermediate supports and openings require individual layouts.
- **Vertical bracing.** Use active axes 02, 06, 10, 14 and 18 in each direction plus each tier’s two outermost axes, counting overlaps once. Tier 1 therefore uses 01, 02, 06, 10, 14, 18 and 19. Stack two 300 × 300 m X panels per bay per tier along these lines. The resulting 1,760 panels need intermediate braced posts and lateral restraint at belt crossings. Each diagonal follows five 60 m rises. Its full 424 m path is a geometric length.
- **Terrace junctions.** Tie the terminating ring into the next ring at the roof belt. Resolve changes of bracing plane there. Keep alternate paths around movement joints and transit portals. For an assumed expansion coefficient of 2.5 µm/m/K and 50 K change, free movement is 37.5 mm per bay and 700 mm across the base.
- **Foundations.** Map each node to competent rock using local boreholes. Check differential settlement between the central and outer rings. Keep public shafts separate from structural service access. Coordinate with INF-STD-002, INF-STD-004, INF-STD-005 and CAE-007 before fixing sockets or foundation depths.

## Passenger circulation

The inner APM loop is a 900 m square with full-height transfer halls at all combinations of X and Y coordinates 2350 and 3250 m. Route two north–south links on those X coordinates to the outer loop. Center the outer loop 250 m inside each face. The loops coincide on Tier 8, yielding 60 proposed corner halls across eight tiers. These are planning centerlines. Offset passenger decks vertically from belts and detail each crossing of a braced plane before fixing clearances. Keep freight on separate routes from the subterranean network.

## Southwest park

![Park support positions and spire clearance](Megacenter-Park-Grid.png)

Reserve 2,500 × 2,000 m for the four park lands with an initial 2–3 km² opening phase. The 56 interior reservations and seven half reservations along the east boundary consume 0.2142 km², or 4.284%. The remaining 4.7858 km² still includes circulation, bracing, utilities and setbacks.

Keep the Spire of Aeon at (1250, 1000). X05-Y04 stands 50 m east and continues to 2,400 m. Its reservation starts just 20 m east of the spire center. Check the attraction base and maintenance envelope against that limit. A broader base could extend west around the reservation. Route the east approach along Y = 1150 m to the north approach at X = 1250 m. Provide independent south and west access and a park station at (250, 250).

## Gravity screening

Use Caelion gravity of 9.055078 m/s² without gravitic relief. Assume CM-500 at 3.3 t/m³ and CM-400 at 3.0 t/m³. Assign equivalent material areas of 0.25 m² per lace, 2 m² per belt link and 0.60 m² per panel diagonal. Add 8% for connections. Apply 650 kg/m² to 175 km² of developed space.

| Quantity | Trial result |
|---|---:|
| Primary frame | 224.964 million tonnes |
| Developed space allowance | 113.750 million tonnes |
| Combined above grade | 338.714 million tonnes |
| Vertical force | 3,067.085 GN |
| Mean pressure including a hypothetical 5 m solid raft at 3 t/m³ | 0.234 MPa |

Distribute each tier’s frame equally among active nodes and its developed load by tributary area. Use 300 m tributary width on interior axes and 250 m at edges. Divide the accumulated node force by 19π m² for average axial stress. The [node register](Megacenter-Node-Register.csv) covers all 361 positions.

| Node | Force GN | Stress MPa |
|---|---:|---:|
| X01-Y01 | 1.962 | 32.87 |
| X05-Y04 | 8.749 | 146.57 |
| X09-Y07 | 17.658 | 295.82 |
| X10-Y10 | 22.199 | 371.90 |

The frame alone accounts for about two thirds of modeled mass. Refine tube sizing by height and supported tiers before committing to a uniform section. The estimate omits separate allowances for secondary framing beyond the developed-space budget, facade, concentrated attractions, reservoirs and foundation works. It cannot establish capacity under buckling, uneven occupancy, local joint failure, storms, seismic loading or thermal restraint. The next detailed study should cover the Tier 1 park and the first terrace transfer belt together.

## Reproducible calculation

Run with Python 3 in the extracted folder to regenerate the CSV. Masses in the script use tonnes.

```python
from math import pi,hypot
from collections import Counter
import csv
tiers=[];total=0
for i,area in enumerate([35,29,24,23,20,19,15,10]):
 r=9-i
 n=2*r+1
 b=2*300*r+200
 planes=[k for k in range(-r,r+1) if k%4==0 or abs(k)==r]
 # four hollow tubes, X bracing on four 36 x 60 faces, belt trusses and X braces
 tubes=n*n*4*4.75*pi*600*3.3
 lace=n*n*10*8*hypot(36,60)*.25*3
 belts=2*n*(n-1)*10*300*2*3
 X=2*len(planes)*(n-1)*2*2*hypot(300,300)*.6*3
 frame=(tubes+lace+belts+X)*1.08
 decks=area*650000
 total+=frame+decks
 tiers.append((n,b,planes,frame,decks))
 print(i+1,n*n,(n-1)**2,planes,*(round(a/1e6,3) for a in [tubes,lace,belts,X,frame,decks,frame+decks]))
print('totals',sum(t[0]**2 for t in tiers),sum((t[0]-1)**2 for t in tiers),total/1e6, total*9055.078/5600**2/1e6+.135826)
items=[]
for i in range(-9,10):
 for j in range(-9,10):
  x=2800+300*i;y=2800+300*j
  top=min(8,10-max(abs(i),abs(j)))
  load=0
  for n,b,planes,frame,decks in tiers[:top]:
   s=1 if abs(i)<n//2 else 250/300
   t=1 if abs(j)<n//2 else 250/300
   load+=frame/n**2+decks*90000*s*t/b**2
  park='interior' if x<2500 and y<2000 else 'east edge' if x==2500 and y<2000 else ''
  items.append([f'X{i+10:02}-Y{j+10:02}',x,y,top,top*600,park,load*9.055078/1e6,load*9.055078/1e3/(19*pi)])
print(Counter(t[3] for t in items),Counter(t[5] for t in items),items[180],items[0],sum(t[6] for t in items),total*9.055078/1e6)
assert abs(sum(t[6] for t in items)-total*9.055078/1e6)<.001
assert len(items)==361
for k in range(8):assert sum(t[3]>k for t in items)==(19-2*k)**2
with open('Megacenter-Node-Register.csv','w',newline='') as f:
 w=csv.writer(f)
 w.writerow(['Node','East_m','North_m','Top_tier','Top_m','Park_zone','Trial_vertical_GN','Trial_axial_MPa'])
 for t in items:w.writerow(t[:6]+[round(a,3) for a in t[6:]])
for x,y in [(1300,1000),(2500,1900),(2200,1900),(100,100)]:
 print(next(t for t in items if t[1]==x and t[2]==y))
print(sum(t[3] for t in tiers)/1e6, sum(t[3] for t in tiers)*.2/1e6)
print(sum(2*t[0]*(t[0]-1)*10 for t in tiers),sum(2*len(t[2])*(t[0]-1)*2 for t in tiers))
```
