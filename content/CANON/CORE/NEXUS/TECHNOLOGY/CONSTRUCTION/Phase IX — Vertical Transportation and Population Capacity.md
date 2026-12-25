---
title: Vertical Transportation and Population Capacity
phase: IX
status: Proposed engineering study
tags: [nexus-earth, unity-city, engineering, transportation]
---
# Phase IX — Vertical Transportation and Population Capacity

**Recommendation.** Use 36,000 residents for the compact Diplomatic District Tri-Petal, 1.8 million for the 700 m base alternative and 2 million for the 750 m base reference. The larger towers can accommodate these populations by floor area. The deciding operating question is how many people need to reach ground level at once.

## Canon and scope

[UC-DIS-004 Residential Arcologies](https://docs.google.com/document/d/1jma_qTvxHK3LAXQkY7sr7hxt7S-LgoU6/edit) specifies **500,000–2 million residents per individual arcology**. Both 6 km concepts fit that range. The compact Tri-Petal is best treated as a residential tower within a larger district or linked complex. That classification is a proposal. If it must qualify individually, its current geometry falls short. Even 100% of its gross floor area would provide only 9.73 m² per resident at 500,000 people, leaving no separate area for services.

[INF-STD-008 Standardized Elevator Systems](https://docs.google.com/document/d/1IZczmM1WAoGL-DLuGd95laYQwOfhWfVO/edit) defines the four classes below. [INF-STD-004 Building Resource Spine Standard](https://docs.google.com/document/d/1SwbrMwsDaUi5f5HW9mF26nD6Kf1MFjpl/edit) integrates utilities, water, waste and essential services. [TECH-MGS-001](https://docs.google.com/document/d/1m4jkzhe-vXeqGkIOaVYdqlg3-yEbsL7c/edit) permits multidirectional gravitic travel. Speeds, trip rates, area shares and service targets below are study assumptions. The structural case follows [[Phase VIII — Gravitic Augmentation and Failure Conditions]].

## 1. Floor area and housing

For a square linearly tapered tower of height H, base W and crown 0.4W, gross deck area is 0.52 W²H/6. The staggered compact building uses the integrated circular sections from [[Phase VI-C — Staggered Petal Arcologies]]. Reserve 15% of geometric area for shafts, penetrations and voids. Half of built decks go to housing, including internal residential circulation. Apartments receive 80% of the housing allocation. Thus private apartment space occupies 34% of geometric area.

|Measure|Compact Tri-Petal|700 m square|750 m square|
|---|---:|---:|---:|
|Height|1,800 m|6,000 m|6,000 m|
|Gross deck area, km²|4.866|254.800|292.500|
|Built decks, km²|4.136|216.580|248.625|
|Private apartment budget, km²|1.655|86.632|99.450|
|Residents at 35 m² each|47,272|2,475,200|2,841,429|
|Residents at 45 m² each|36,767|1,925,156|2,210,000|
|Residents at 55 m² each|30,082|1,575,127|1,808,182|
|Selected residents|36,000|1,800,000|2,000,000|
|Private area budget per resident|45.96 m²|48.13 m²|49.73 m²|

Capacity rows are rounded area quotients, not approved occupancy limits. The 750 m tower has 14.8% more floor area than the 700 m tower. At equal 1.8 million occupancy, it allows 55.25 m² per person.

### Example housing mix

For each four apartments, allow one 54 m² single, two 99 m² two-person units and one 144 m² four-person home. This houses nine people in 396 m², averaging 44 m² each. At the selected populations this suggests 16,000, 800,000 and approximately 888,889 apartments. The remaining private-area budget can support accessible layouts, larger families, guest housing and turnover. Vacancies and household composition require their own survey.

### Built deck program

Areas in km². Built circulation is separate from open shaft area. Designated refuge space is counted once.

|Use|Share|Compact|700 m|750 m|
|---|---:|---:|---:|---:|
|Residential including common rooms|50%|2.068|108.290|124.313|
|Commerce, employment and hospitality|10%|0.414|21.658|24.863|
|Transfer concourses and public circulation|8%|0.331|17.326|19.890|
|Education and childcare|5%|0.207|10.829|12.431|
|Healthcare, public safety and administration|3%|0.124|6.497|7.459|
|Parks, sports and culture|6%|0.248|12.995|14.918|
|Agriculture and food processing|5%|0.207|10.829|12.431|
|Refuge and emergency logistics|4%|0.165|8.663|9.945|
|Mechanical plant, pressure systems and logistics|9%|0.372|19.492|22.376|

For the two-million case, a trial 16% school-age share means 320,000 places. An illustrative 1,000-seat campus equivalent yields 320 units distributed by population. A planning allowance of three staffed beds per thousand implies 6,000 beds, or twenty 300-bed equivalents, alongside neighborhood clinics. These are fiction-planning scenarios. The agricultural allocation is 6.22 m² per resident before growing racks, aisles and processing. Food self-sufficiency is unresolved. A separate utility budget must cover lighting, water, waste heat and imports.

## 2. How a resident travels

The 6 km tower contains ten 100-level districts, each 600 m tall. Each contains five 20-level neighborhoods with a transit landing near the middle. Retain the 60 m structural bands as utility interfaces and emergency crossovers. Offset passenger halls from major trusses. Place schools, groceries and primary care within neighborhoods. Distribute hospitals, large parks and commerce among districts. Keep the transit path inside compatible pressure zones with controlled transfer lobbies.

A resident on level 968 boards a local car for the neighborhood landing near level 970, changes to a shuttle for the level 950 district exchange, then boards a nonstop express to grade. A trip to a nearby school could use only the local system. The ground-bound option crosses two transfer points. Direct express travel from level 950 takes about 253 seconds in motion under the trial speed profile. Adding waits, walking, pressure transitions and boarding will lengthen the journey.

Use multiple transfer halls around the core and perimeter. For the 750 m base, a direct cross-building path at grade takes almost nine minutes at an assumed 1.4 m/s. A trial 8 m/s horizontal shuttle with 1 m/s² acceleration and braking covers that distance in about 102 seconds before dwell. Put retail and queue entrances off the through routes. Keep freight movements on independent paths.

## 3. Lift sizing

|Class|Recorded cabin|Proposed use|
|---|---|---|
|ELS-2|2 × 2 m|Restricted engineering and resource spine inspection|
|ELS-4|4 × 6 m, about 40–60 people|Local, district and express passenger service|
|ELS-6|6 × 8 m|Supply runs, hospital support, emergency logistics|
|ELS-8|At least 8 × 12 m|Heavy plant and oversized freight to logistics decks|

Count 40 passenger boardings per ELS-4 departure. Assume one car per shaft segment, no multicar credit. Count one loaded direction per round trip. Size each bank for one unavailable car using **ceil(people × five-minute boarding fraction × round-trip seconds / 12,000) + 1**. The factor 12,000 is 40 people × 300 seconds. This measures sustained throughput. It does not predict individual waiting times.

|Service|Five-minute boarding demand|Trial cycle|
|---|---:|---|
|Neighborhood local|6% of neighborhood|90 s including stops|
|District shuttle|4% of district|120 s including stops|
|Ground express|2% of district|Two nonstop runs plus 50 s total terminal time|

These rates count boardings on each tier. A traveler can contribute to all three. Local and district times are targets for destination-dispatched batches. They require validation with stop counts, mobility devices and door dwell. Express acceleration and braking are 1 m/s² with a 25 m/s cap. For distance d and speed v, one-way time is 2√d below v² meters and d/v + v otherwise. This omits jerk and any added pressure-equalization time. Actual pressure gradients may control express capacity.

### District schedule for the 750 m reference

Population follows integrated floor area. Central exchanges sit at the midpoint of each district. The express bank serves that exchange directly from grade. The other banks stay inside their district or neighborhood.

|Levels|Residents|Exchange altitude|Round trip|Express cars|District cars|Local cars|
|---|---:|---:|---:|---:|---:|---:|
|1–100|362,000|300 m|119 s|73|146|170|
|101–200|318,615|900 m|172 s|93|129|151|
|201–300|278,000|1,500 m|220 s|103|113|133|
|301–400|240,154|2,100 m|268 s|109|98|115|
|401–500|205,077|2,700 m|316 s|110|84|100|
|501–600|172,769|3,300 m|364 s|106|71|85|
|601–700|143,231|3,900 m|412 s|100|59|71|
|701–800|116,462|4,500 m|460 s|91|48|60|
|801–900|92,462|5,100 m|508 s|80|38|49|
|901–1000|71,230|5,700 m|556 s|68|30|40|

The lowest district houses 18.1% of the tower population and the highest just 3.56%. The fifth district needs the largest express bank because its longer trip offsets its smaller population. Locate crowd space and services by demand rather than repeating the same floor plan ten times.

### Compact Tri-Petal

Use petal-based residential groups up to 60 levels high with local sectors of up to 20 levels. The core holds shared services, express interfaces and protected circulation. Maintain 60 m crossovers with the limits established by each petal roof. Do not force all express shafts into the slender central core.

|Petal|Residents|Express groups|Express cars|Shuttle cars|Local cars|
|---|---:|---:|---:|---:|---:|
|North|13,386|5|10|13|30|
|Southeast|12,000|5|10|12|26|
|Southwest|10,614|4|8|10|24|
|Total|36,000|14|28|35|80|

The compact case illustrates the cost of small dedicated banks. Fourteen of its 28 express cars provide one-car redundancy. Sharing selected banks across petals could cut the count, but would increase dependence on working crossovers. The final northern, southeastern and southwestern groups terminate at their respective roofs.

## 4. Fleet, shaft area and ground terminals

|Metric|Compact|700 m|750 m|
|---|---:|---:|---:|
|Five-minute ground demand|720|36,000|40,000|
|Grade express shafts|28|841|933|
|District shuttle cars|35|735|816|
|Local cars|80|888|974|
|Total ELS-4 cars|143|2,464|2,723|
|Grade express shaft allowance at 42 m² each|1,176 m²|35,322 m²|39,186 m²|

The 42 m² envelope is an assumed 6 × 7 m shaft for a 4 × 6 m cabin. Banks ending lower down release space above. The 2,723-car total is distributed vertically. Only 933 express runs reach grade in that design.

|Shaft check|700 m|750 m|
|---|---:|---:|
|Grade express share of gross plate|7.21%|6.97%|
|All passenger shafts integrated over height|8.26%|7.99%|
|Largest approximate passenger share on one level|9.71%|9.39%|
|Remaining from 15% at that level|5.29%|5.61%|

The remaining share must also fit protected stairs, structure, utility risers, pressure interfaces, service shafts and voids. As a fit test, reserve one ELS-2 at 12 m², two ELS-6 at 80 m² each and one ELS-8 at 140 m² per independent logistics bank. Eight through-banks would require 2,496 m² at grade. These are placeholder shaft envelopes. Delivery tonnage, refuse schedules, hospital routes and plant replacement paths must determine actual fleet size. Passenger capacity alone does not validate the floor plan.

For 40,000 ground-bound riders in five minutes, the terminal receives 133 people per second on average. Splitting them among eight interchanges gives 5,000 per interchange per five minutes. A hypothetical train taking 1,000 available riders every 60 seconds per interchange would just match that flow with no spare capacity. Through passengers, station dwell, platform clearance and concurrent arrivals require additional capacity. The 2% ground case is deliberately demanding.

## 5. Sensitivity and service failures

|Express assumption|700 m shafts|750 m shafts|
|---|---:|---:|
|1% per five minutes at 25 m/s|429|474|
|2% at 25 m/s|841|933|
|3% at 25 m/s|1,253|1,391|
|2% at 15 m/s|1,134|1,260|

At the slower speed the peak floor share used by ELS-4 shafts rises to 13.20% and 12.78%. At 3% demand it reaches 13.72% and 13.28%. Either case leaves little of the original 15% for other penetrations. Aim for routine external demand near 1% by keeping work, schools and services local. Preserve the 2% case as a stress test until travel surveys support a permanent shaft count.

With one car unavailable in every express bank, the 750 m case provides approximately 40,206 directional places per five minutes. With one-quarter of each bank unavailable, rounded up, about 30,268 of 40,000 passengers can board. Unserved demand grows by 9,732 every five minutes, or roughly 29,196 in fifteen minutes. For the 700 m case the corresponding backlog is about 8,670 per five minutes. Model demand metering at the neighborhood origin, stagger releases and reserve independent medical paths. Do not route a growing queue into pressure doors or emergency crossovers.

## 6. Refuge and emergency movement

The study reserves 4% of built deck area for protected refuge and logistics. To test distribution, assume 10% additional visitors and staff, half the allocation clear for occupants and a planning density of 2 m² per person. These illustrative choices do not establish a life-safety rating.

|Case|People present|Nominal clear-area places|Balance|
|---|---:|---:|---:|
|Compact|39,600|41,363|+1,763|
|700 m|1,980,000|2,165,800|+185,800|
|750 m|2,200,000|2,486,250|+286,250|

Loss of 20% of clear refuge area cuts the 750 m case to 1,989,000 places, a shortfall of 211,000. A whole-building surplus can conceal local shortages. Check adjacent protected sectors independently, including residents who cannot use stairs, oxygen and pressure requirements, water, sanitation, smoke isolation and emergency power. Reconcile refuge areas with separate life-support inventories.

At 40,000 people per five minutes, even an ideal 2.2 million-person descent takes 275 minutes. This is a throughput illustration only. It assumes unlimited feeder, landing and onward capacity. It cannot serve as an evacuation time. A total gravitic outage may remove all normal lift travel. Give no emergency credit to ordinary ELS-4 capacity without verified independent operation. The next design needs protected horizontal transfers, independent recovery power and accessible fallback routes to a tenable zone.

## 7. Phase X decision inputs

- Retain 36,000 as a compact residential planning load. Keep its classification open under UC-DIS-004.
- Use 1.8 million and 2 million as large-tower planning cases. Keep floor area, resident count and peak visitor inventory separate.
- Retain the 750 m frame for the failure study. Reconcile the mass ledger with shafts, pressurized transfer halls, agricultural water and added backup infrastructure. At 100 kg per person including carried effects, 2.2 million occupants add 220,000 t. Replace any existing occupant allowance before adding this amount.
- Test dispatch, door dwell, transfer walking, real pressure transitions, concurrent freight, train headways and outage recovery before freezing population. No resident count in this file constitutes a certified capacity.

## Reproduction

Python 3, standard library. The printed tower summary lists express, shuttle and local cars, one-car-out capacity, quarter-out served demand, average passenger shaft share and estimated peak share. The compact rows list residents and the three car counts.

```python
import math
from math import ceil
def time(d,v):
 return d/v+v if d>=v*v else 2*math.sqrt(d)
def bank(n,rate,cycle):return ceil(n*rate*cycle/(40*300))+1
def tower(W,P,rate=.02,v=25):
 def area(i):return (1-.0006*i)**3
 a=[(area(i)-area(i+100))/.936 for i in range(0,1000,100)]
 ns=[round(x*P) for x in a];ns[-1]+=P-sum(ns)
 rows=[]
 for i,n in enumerate(ns):
  z=600*i+300
  t=2*time(z,v)+50
  e=bank(n,rate,t)
  s=bank(n,.04,120)
  l=[bank(n*(area(j)-area(j+20))/(.936*a[i]),.06,90) for j in range(i*100,i*100+100,20)]
  rows.append((n,t,e,s,l))
 E=sum(r[2] for r in rows)
 cap=sum((e-1)*12000/t for n,t,e,s,l in rows)
 loss=sum(min(n*rate,(e-ceil(e*.25))*12000/t) for n,t,e,s,l in rows)
 vol=sum(e*42*(i*100+50)+s*42*100+sum(l)*42*20 for i,(n,t,e,s,l) in enumerate(rows))/W**2/520
 peak=max((sum(x[2] for x in rows[i+(k>=50):])+s+l[k//20])*42/(W*(1-.0006*(100*i+k+1)))**2 for i,(n,t,e,s,l) in enumerate(rows) for k in range(100))
 return rows,[E,sum(r[3] for r in rows),sum(sum(r[4]) for r in rows),cap,loss,vol,peak]
def petals():
 groups=[]
 for H in [1740,1560,1380]:
  for j in range(0,H,360):
   top=min(j+360,H)
   def vol(z):return H*(1-(1-.6*z/H)**3)
   A=vol(top)-vol(j)
   n=round(36000*A/(4680*.936))
   if H==1380 and top==1380:n-=1
   t=2*time((j+top)/2,25)+50
   l=[bank(n*(vol(min(z+120,top))-vol(z))/A,.06,90) for z in range(j,top,120)]
   groups.append([H,j,n,bank(n,.02,t),bank(n,.04,120),sum(l)])
 return groups
for w,p in [(700,1800000),(750,2000000)]:
 for r,v in [(.01,25),(.02,25),(.03,25),(.02,15)]:print(w,r,v,tower(w,p,r,v)[1])
for h in [1740,1560,1380]:print(h,[sum(row[i] for row in petals() if row[0]==h) for i in range(2,6)])

```
