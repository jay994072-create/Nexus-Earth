---
title: Phase VI-C — Staggered Petal Arcologies
tags: [nexus-earth, unity-city, engineering]
---
# Phase VI-C — Staggered Petal Arcologies

**Recommendation.** Retain the 1,740 / 1,560 / 1,380 m skyline as the architectural option. Carry it into foundation studies with an upgraded shear frame and the equal-area 1,560 m trio as a control. The stagger saves weight compared with three full-height petals, but it increases directional sway and twist compared with level roofs of equal floor area.

![Base plan and wind-direction comparison](Staggered-Petals-Wind-Response.png)

## 1. Building schedule

|Body|Bearing|Height|6 m modules|60 m link elevations|
|---|---:|---:|---:|---:|
|Shared core|Center|1,800 m|300|30 possible|
|North|0°|1,740 m|290|29|
|Southeast|120°|1,560 m|260|26|
|Southwest|240°|1,380 m|230|23|

All three arms reach the 1,380 m transfer level. Three bands above it serve north and southeast only. The next three serve north only. The last 60 m is core alone. Align observation gardens with the three petal roofs. Reserve space at each termination for load transfer, flexible utilities and movement joints.

Each petal is 169.7 m across at grade and 67.9 m at its own roof. The 60 m core tapers to 24 m. The surrounding circle measures 421.7 m at grade. Each roof provides about 3,619 m² before structure, access and planting setbacks. The combined gross deck area is 9.616 km² and operating mass is 7.083 million tonnes, including 235,277 tonnes of links. Added rooftop water and soil beyond the Phase III allowances require separate loads.

## 2. Equal area comparison

The core remains 1,800 m. For identical base diameters and linear taper ratios, equal total petal height gives equal gross area. All rows below except the full-height reference have the same 4,680 m sum. The two wind cases use 70 m/s at all elevations and 360 directions. Each entry is the maximum of its own directional scan.

|Petal heights, m|Gross km²|Combined sway, m|Separate sway, m|Combined twist, °|Separate twist, °|
|---|---:|---:|---:|---:|---:|
|1,800 / 1,800 / 1,800|11.027|2.990|4.386|0.0745|0.0000|
|1,560 / 1,560 / 1,560|9.616|2.317|3.187|0.0559|0.0000|
|1,680 / 1,560 / 1,440|9.616|2.473|3.209|0.0808|0.0360|
|1,740 / 1,560 / 1,380|9.616|2.600|3.274|0.0972|0.0573|
|1,800 / 1,560 / 1,320|9.616|2.757|3.375|0.1165|0.0806|

Against three full-height petals the selected design loses 12.8% of gross area and reduces combined sway by 13%. Against the equal-area control it raises combined sway by 12.2% and absolute twist by about 74%. A 120 m step preserves all the floor area of the selected design with 0.127 m less peak combined sway. Both tests still leave the single-tower alternative in [[Phase VI-B — Bundled Petal Arcologies]] worth retaining.

**Reading the torque results.** Separate exposure puts undisturbed wind on each circular body. For three identical petals the individual torques cancel exactly under this idealization. Combined exposure applies pressure once to each visible strip. Even with equally tall petals, the projected silhouette can have an offset midpoint at oblique angles. Neither case captures all aerodynamic interactions or defines a guaranteed upper bound.

## 3. Direction and load effects

The selected design’s combined case ranges from 1.94 to 2.60 m at the core crown. The maximum lies along 63°/243°. Peak absolute twist is near 92°/272°. The peak direct overturning moment is 1.169 TN·m. Peak base torque is 39.09 GN·m. The separate case gives 1.526 TN·m and 8.90 GN·m respectively. More total drag need not produce more torque when opposing forces balance.

|Steady speed|Combined peak sway|Separate peak sway|
|---|---:|---:|
|20 m/s|0.21 m|0.27 m|
|35 m/s|0.65 m|0.82 m|
|50 m/s|1.33 m|1.67 m|
|70 m/s|2.60 m|3.27 m|

Speed scaling uses the square of the speed ratio at unchanged tangent stiffness. Results are static displacements at the central core. No dynamic peak factor is included.

## 4. What to reinforce

|Case at 70 m/s|Operating Mt|Combined sway, m|Separate sway, m|Combined twist, °|
|---|---:|---:|---:|---:|
|421.7 m envelope, nominal|7.083|2.60|3.27|0.0972|
|Same, half link stiffness|7.083|2.94|3.70|0.0972|
|Same, double web stiffness|7.274|2.21|2.78|0.0486|
|300 m envelope, nominal|4.977|2.97|3.72|0.1371|
|300 m envelope, double web stiffness|5.168|2.60|3.25|0.0685|

The comparison line H/500 is 3.60 m. Halving link stiffness crosses it under separate exposure. Double web stiffness represents an additional brace network with a 191,333 tonne allowance, not a sized reinforcement package. The compact version retains primary member sections while reducing gross deck area to 4.866 km². Its crown clearances and framing need a separate fit check. The twist approximation depends only on the shear network, so it cannot measure how much radial link upgrades change torsion.

## 5. Model and verification

Use the corrected Caelion gravity and atmosphere from [[Caelion Gravity Correction Addendum — Phases I–V]]. Rated moduli, frame mass allocation and 75% bending stiffness follow Phase VI-B. All bases are fixed. No active stabilization is assumed.

- Each lobe tapers over its own height. Its center tracks the common core taper at 42% of the reference diameter at each elevation. Completed petals stop contributing load, mass and stiffness above their roofs.
- Each 10 m cell uses two translations, two bending rotations and four axial displacements. An unused ninth storage slot is isolated. Radial springs every 60 m resist differential axial motion relative to core rotation. The centroidal axial model neglects initial differential settlement and dead-load curvature. Gravity softening uses the cumulative weight above the cell.
- Wind strips use ½ρV² times 1.2. Project circles normal to each wind axis and integrate the union of their intervals or the sum of the individual intervals. Torque uses the first moment about the core axis. A separate static torsion estimate integrates torque divided by a shear rigidity weighted by squared lever arm. It omits flexure–torsion coupling and inertia. Translational sway excludes extra perimeter travel due to twist.
- Phase VI-B used a single equivalent rotation for the entire group. This version resolves individual axial shortening, active shear share and direction-dependent loading. The recalculated full-height control is the appropriate comparison. Do not splice Phase VI-B absolute displacements into this table.
- Reducing cell height from 10 to 5 m changed the selected combined maximum from 2.60041 to 2.60039 m. The solve checks its force residual. Numerical agreement cannot validate wake physics, actual joint behavior or the assumed stiffness.

The study does not establish reduced vortex shedding, resonance, acceleration comfort or wind safety. Before choosing an occupied design, investigate asymmetric permanent loading, independent lobe modes, opposing motion, roof transition joints, foundation rotation and local winds at garden terraces. Keep the highest roof openings and garden access provisional.

## Reproduction

Python with NumPy and SciPy. The first output gives gross square kilometers, total Mt and link Mt. The response array indexes displacement in meters, absolute torque in GN·m, absolute twist in degrees, direct moment in TN·m and direct force in GN, then combined or separate exposure, then wind bearing.

```python
import numpy as np
from scipy.sparse import coo_matrix
from scipy.sparse.linalg import splu
def model(Hs,h=10,step=1,web=1,link=1,D=300):
 H=np.array([1800,*Hs]);N=1800//h
 ang=np.deg2rad([0,0,120,240])
 dirs=np.array([np.sin(ang),np.cos(ang)]).T;dirs[0]=0
 A=np.array([60]+[8*4.75*np.pi]*3)
 def geometry(z):
  B=D*(1-z/3000);d=D*np.sqrt([.04,.32,.32,.32])*(1-.6*z/H)*(z<=H)
  return B,d,dirs*.42*B
 def ids(i):return np.arange(9*i,9*i+9)
 data=[];ii=[];jj=[]
 def k(ind,mat):
  ii.extend(np.repeat(ind,len(ind)));jj.extend(np.tile(ind,len(ind)));data.extend(mat.ravel())
 M=[]; gross=0;ml=0;sec=[]
 for i in range(N):
  z=(i+.5)*h;B,d,r=geometry(z);live=d>0
  ar=np.pi*d*d/4;gross+=ar.sum()*h/6
  m=10.185585e9*h/6000*A/A.sum()*live+20.154972885827636e9*ar*h/(46800*6000)
  m+=.72e9*h/6000*(web-1)*A/A.sum()*live
  if (i+1)*h%60==0:
   R=.42*geometry((i+1)*h)[0];depth=min(30,R*.6);L=np.hypot(R,depth)
   m[1:]+=1.3*3000*8*L*live[1:];ml+=1.3*3000*8*L*live[1:].sum()
  M.append(m.sum());sec.append((z,B,d,r,live))
 M=np.array(M);P=9.05507849*(M[::-1].cumsum()[::-1]-.5*M)
 bearings=np.deg2rad(np.arange(0,360,step));wind=np.array([np.sin(bearings),np.cos(bearings)]).T
 perp=np.array([-wind[:,1],wind[:,0]]).T
 F=np.zeros((9*(N+1),2*len(wind)));torques=[];GJ=[];forces=[]
 for i,(z,B,d,r,live) in enumerate(sec):
  ind=ids(i+1);old=ids(i)
  I=sum(A[1:]*(11.3125+(.42*d[1:])**2/2)*live[1:])+60*(.4*d[0])**2/2
  b=.9*B*np.sin(np.pi/24);S=24*350e9*.6*b*b*30/(b*b+900)**1.5*web
  Sj=S*A*live/A.sum()
  GJ.append(sum(Sj*((r*r).sum(1)+(.4*d)**2)))
  for j in range(2):
   k([old[j],ind[j],old[j+2],ind[j+2]],sum(Sj)*h*np.outer([-1/h,1/h,-.5,-.5],[-1/h,1/h,-.5,-.5]))
   k([old[j],ind[j]],-P[i]/h*np.array([[1,-1],[-1,1]]))
   k([old[j+2],ind[j+2]],.75*450e9*I/h*np.array([[1,-1],[-1,1]]))
  for j in range(4):
   if live[j]:k([old[4+j],ind[4+j]],.75*450e9*A[j]/h*np.array([[1,-1],[-1,1]]))
   else:k([ind[4+j]],np.array([[1e10]]))
  if (i+1)*h%60==0:
   _,_,rs=geometry((i+1)*h);R=.42*geometry((i+1)*h)[0];depth=min(30,R*.6);L=np.hypot(R,depth)
   for j in range(1,4):
    if live[j]:
     v=[*rs[j],1,-1];k(ind[[2,3,4+j,4]],link*350e9*8*depth**2/L**3*np.outer(v,v))
  lateral=perp@r[live].T
  widths=d[live]
  le=lateral-widths/2;ri=lateral+widths/2
  order=le.argsort(axis=1);le=np.take_along_axis(le,order,1);ri=np.take_along_axis(ri,order,1)
  le[:,1:]=np.maximum(le[:,1:],np.maximum.accumulate(ri,axis=1)[:,:-1]);le=np.minimum(le,ri)
  T=288.15-.0065*z;rho=108000*(T/288.15)**(9.05507849/(287.05*.0065))/(287.05*T)
  q=.6*rho*70**2*h
  f=q*np.r_[(ri-le).sum(1),np.full(len(wind),widths.sum())]
  torque=q*np.r_[((ri**2-le**2)/2).sum(1),lateral@widths]
  torques.append(torque);forces.append(f)
  for m in [old,ind]:F[m[:2]]+=.5*f*np.tile(wind.T,2)
  k([ind[8]],np.array([[1e10]]))
 K=coo_matrix((data,(ii,jj)),shape=(len(F),len(F))).tocsc()[9:,9:]
 sol=splu(K).solve(F[9:]);assert np.linalg.norm(K@sol-F[9:])/np.linalg.norm(F[9:])<1e-5
 y=np.linalg.norm(sol[-9:-7],axis=0)
 tau=np.array(torques)
 twist=(((tau[::-1].cumsum(0)[::-1]-.5*tau)/np.array(GJ)[:,None])*h).sum(0)
 Z=(np.arange(N)+.5)*h
 a=np.array([y,np.abs(tau.sum(0))/1e9,np.abs(twist)*180/np.pi,Z@forces/1e12,np.sum(forces,axis=0)/1e9]).reshape(5,2,-1)
 return np.array([gross/1e6,M.sum()/1e9,ml/1e9]),a
cases=[[1800]*3,[1560]*3,[1680,1560,1440],[1740,1560,1380],[1800,1560,1320]]
for H in cases:
 m,a=model(H)
 print(H,m.round(4),a.max(2).round(4).T,a[0,0].min(),a.argmax(2)[:,0])
for h in [20,10,5]:
 m,a=model(cases[3],h=h,step=1)
 print(h,m,a.max(2).T,a[0,0].argmax())
for D in [300,300/(.84+np.sqrt(.32))]:
 for l,w in [(.5,1),(1,1),(1,2)]:
  m,a=model(cases[3],link=l,web=w,D=D)
  print(D,l,w,m,a.max(2)[0:3])
```
