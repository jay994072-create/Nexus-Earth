---
title: Phase VII — Foundations, Geology and Seismic Resistance
tags: [nexus-earth, unity-city, engineering]
---
# Phase VII — Foundations, Geology and Seismic Resistance

**Unity City • Comparative engineering study • Passive foundation response**

Reserve a **400 m underground diameter** for the next study of the 300 m staggered Tri-Petal. Keep 440 m as a sensitivity case where corridors permit. Pair the original 421.7 m envelope with a 440 m raft. These are planning envelopes. Bearing capacity, fault exposure, seismic performance and final raft thickness remain open.

The compact design gains more from widening the raft in resistance to rocking than it gains in wind comfort. Increasing the diameter from 320 to 400 m raises the modeled onset of contact loss by 41%, while reducing crown motion by only 36 mm in the separate-exposure wind test.

## 1. Canon basis

[CAE-002 — Continents of Caelion](https://docs.google.com/document/d/1hHqRIrzwSoHQ08K119ac--eMZ_kgyvlt/edit) locates Unity City on western coastal Aurelia. [CAE-001 — Caelion](https://docs.google.com/document/d/17JlrOpNps3pCnrrUiAICOKY-Gi1wOZCi/edit) records tectonically active mountain ranges. Neither establishes a local fault or a stable craton beneath the capital. [Unity City](https://docs.google.com/document/d/1sRIXRNkbfJTpA-o4DY3EXldyj29rgEJp/edit) supplies no site elevation or subsurface section. Use 9.05508 m/s² throughout.

[INF-STD-005 — Megastructure Foundation Standard](https://docs.google.com/document/d/1owpAGwsDn437o1XTsFeAhLwz4E1FBksZ/edit) establishes the following typical arrangement.

|Component|Recorded provision|Application to this study|
|---|---|---|
|Primary member|10 m diameter|Individual load-bearing member within the building|
|Flared base|15 m diameter|Local load transfer into the foundation|
|Bedrock socket|15 m diameter, 20–30 m deep|Socket penetration begins at competent rock|
|Internal sub-columns|14 or more|Independent pins for tension and compression transfer|
|Smart Foundation Buffer|1 m magnetorheological elastomer|Variable stiffness and damping, no numerical credit here|
|Monolithic raft|Core and perimeter grid tied together|Shared distribution below the central core and petals|

The 60 m architectural core contains multiple structural elements. A 10 m member is not the entire core. The cited 1,100–1,300 supports in a 700 m civic example do not establish the Tri-Petal socket count.

**Open standards conflict.** [INF-STD-002 — Compact Megastructure Floor & Structural Standards](https://docs.google.com/document/d/1xcb9amCz1x6o_0ni9_PNTOhrWRjM5SBI/edit) specifies a 12 m socket for a 15 m flare and 10 m primary member. Use the foundation-specific 15 m reference provisionally. Equal nominal diameters still require installation clearance. One possible reconciliation is a 12 m lower shaft and enlarged seat above it. This interpretation needs confirmation before either record changes.

**Interface to resolve.** The molecular docking collar, graphene base ring and damping layer must have a defined path for compression, uplift and shear. Rigid pins crossing a compliant isolation plane can short-circuit its movement. Require an interface section showing where the pins terminate, where the buffer deforms and how lifts and utilities cross the moving joint. Buffer thickness alone gives no displacement rating.

## 2. Loads and site assumptions

Retain the double-web cases from [[Phase VI-C — Staggered Petal Arcologies]] with core and petal heights of 1,800, 1,740, 1,560 and 1,380 m. Use a circular rigid raft with **5 m equivalent solid thickness** at 3,000 kg/m³ for mass accounting. Actual structural depth could differ. No excavation relief, buoyancy, basement or socket mass is included. The diagonal link masses are assigned to their respective lobes.

|Quantity|Wide|Compact|
|---|---:|---:|
|Building envelope diameter|421.7 m|300 m|
|Initial raft diameter|440 m|320 m|
|Above-ground mass|7.274 Mt|5.168 Mt|
|Raft allowance|2.281 Mt|1.206 Mt|
|Combined vertical force|86.52 GN|57.72 GN|
|Mean contact pressure|0.569 MPa|0.718 MPa|
|Tower center of mass above grade|673.8 m|710.9 m|
|Tower center of mass east / north|2.23 / 3.63 m|1.49 / 2.42 m|
|Combined gravity eccentricity|3.24 m|2.31 m|
|Gravity-only edge pressure, first order|0.535–0.603 MPa|0.676–0.759 MPa|

The stagger shifts both centers of mass northeast. Test moving selected tanks and plant rooms southwest before adding permanent ballast. Include full, depleted and maintenance tank states. The foundation’s average pressure cannot be used as the bearing stress beneath an individual flare.

**Local anchorage check.** A 15 m circular base covers 176.7 m². Assigning all 65.87 GN of the wide tower to just 24 such flares would demand about 15.5 MPa on each base before any uneven load sharing. This deliberately simplified comparison demonstrates why the raft, core, socket side resistance and independent pins must be analyzed together. It is not a proposed load distribution.

## 3. Ground stiffness and rocking

No boring log or local earthquake spectrum was established in the Drive records reviewed. The three shear moduli are hypothetical effective half-space values. They are independent of bearing strength. For Poisson ratio 0.25, a rigid surface disk has trial vertical stiffness 4GR/(1−ν) and rocking stiffness 8GR³/[3(1−ν)]. The model uses the latter as a rotational spring. No lateral sliding, foundation inertia or damping credit is included. See [NIST GCR 12-917-21, Soil-Structure Interaction for Building Structures](https://www.nist.gov/publications/soil-structure-interaction-building-structures) for background.

|Effective G|Wide elastic movement|Compact elastic movement|Wide crown sway|Compact crown sway|
|---|---:|---:|---:|---:|
|Fixed support|0|0|2.777 m|3.248 m|
|0.5 GPa|147 mm|135 mm|2.935 m|3.547 m|
|2 GPa|37 mm|34 mm|2.816 m|3.323 m|
|10 GPa|7 mm|7 mm|2.785 m|3.263 m|

The first two result columns are mean vertical elastic compression, not differential or long-term settlement. Crown sway is incremental motion under the 70 m/s separate-exposure case. Under combined exposure at 2 GPa it is 2.245 m and 2.653 m respectively. Permanent gravity lean is separate. The softer compact case has only 53 mm remaining against the illustrative 3.6 m line. That difference is small relative to the uncertainty.

## 4. Seismic sensitivity

Apply a uniform horizontal inertia force to each tower mass equal to a fraction c of its local weight. Sweep 360 bearings and include permanent eccentricity and gravity amplification. Evaluate independently of wind. **The coefficient c is a test load ratio. It is neither predicted ground acceleration nor a site-specific earthquake rating.**

At G = 2 GPa, nominal full-contact pressure is W/(πR²) ± 4M/(πR³). The first zero occurs at eccentricity R/4. This linear pressure diagnostic is separate from the elastic half-space stiffness approximation. Once contact is lost the pressure distribution must be recomputed with unilateral contact and anchor tension.

|c|Wide base shear|Wide edge range, MPa|Compact base shear|Compact edge range, MPa|
|---|---:|---:|---:|---:|
|1%|0.659 GN|0.480–0.658|0.468 GN|0.568–0.868|
|3%|1.976 GN|0.370–0.768|1.404 GN|0.351–1.085|
|5%|3.293 GN|0.259–0.879|2.340 GN|0.134–1.301|
|10%|6.587 GN|Contact loss indicated|4.680 GN|Contact loss indicated|

At 5%, the overturning moments are 2.590 and 1.878 TN·m. First loss of compression occurs around c = 9.70% and 6.24%. The support system may still carry tension through anchors. The present model stops at first contact loss and cannot establish overturning failure, sliding resistance or socket pullout.

### Compact raft diameter sweep

All rows retain the 300 m building. Added dead weight and radius both affect the result. The plan assumes a centered disk. Verify actual clearances against utility galleries, neighboring foundations and rail corridors.

|Diameter|Extension beyond building per side|Raft mass|First contact loss, c|70 m/s separate sway|
|---|---:|---:|---:|---:|
|320 m|10 m|1.206 Mt|6.24%|3.323 m|
|360 m|30 m|1.527 Mt|7.44%|3.301 m|
|380 m|40 m|1.701 Mt|8.09%|3.293 m|
|400 m|50 m|1.885 Mt|8.78%|3.286 m|
|420 m|60 m|2.078 Mt|9.50%|3.281 m|
|440 m|70 m|2.281 Mt|10.26%|3.277 m|

The 400 m option adds about 679,000 tonnes over the initial compact raft. The 440 m option just clears the 10% test and adds another 396,000 tonnes. Compare these with engineered tension anchors before committing to excavation.

### Vibration periods

|At 2 GPa|Wide, seconds|Compact, seconds|
|---|---:|---:|
|First lateral pair|14.20 / 14.14|16.02 / 16.00|
|Second pair|4.49 / 4.39|4.80 / 4.70|
|Third pair|2.34 / 2.27|2.49 / 2.38|

The first pair captures roughly 57% of translational mass in each direction. Six modes capture about 85–87%. A first-mode analysis would miss substantial participating mass. These are undamped modes with a massless rotational spring. Derive actual demands from local spectra and time histories including higher modes, vertical response, torsion, three-component input, soil nonlinearity and frequency-dependent impedance. Test active, passive power-loss and locked-buffer states separately.

## 5. Six-kilometer comparison

For the square towers from [[Phase VI-A — Arcology Geometry and Height Optimization]], a trial disk diameter of 1.5 times base width encloses the square. Apply the same 5 m raft mass assumption. Values below are first-order geometric screens only.

|Base width|Raft diameter|Total gravity force|Mean pressure|Moment at first zero edge pressure|
|---|---:|---:|---:|---:|
|300 m|450 m|296 GN|1.863 MPa|16.67 TN·m|
|650 m|975 m|1,391 GN|1.863 MPa|169.55 TN·m|
|700 m|1,050 m|1,613 GN|1.863 MPa|211.76 TN·m|
|900 m|1,350 m|2,667 GN|1.863 MPa|450.06 TN·m|

The constant pressure follows from mass and footprint both scaling with width squared. The original 300 m case already produced 21.72 TN·m in the Phase VI 50 m/s reduced-stiffness calculation, beyond this trial disk’s full-contact limit. Retain the 650 and 700 m alternatives for independent interaction models. The Commercial Megacenter needs a separate stepped-pyramid load map and underground layout.

## 6. Site investigation and Phase VIII handoff

1. Establish rockhead elevation and weathering below every petal, the central core and the raft perimeter. Map discontinuities, voids, active faults and shear zones. The socket depth in INF-STD-005 begins below the rockhead.
2. Check coastal sediments, groundwater variation, buoyancy, liquefaction and lateral spreading. Coastal location alone cannot establish any of these hazards.
3. Measure shear-wave velocity, cyclic degradation, damping, rock mass strength and permeability. Test compression, uplift, cyclic shear and group interaction of representative sockets. Resolve joint clearances and load sharing before assigning anchor counts.
4. Check construction stages as petals stop at different heights. Monitor differential core settlement, lift alignment, bridge movements, pore pressure and load reversal at the northeast and southwest edges.
5. For Phase VIII, compare the unassisted response against variable damping and gravitic support. Preserve independent passive load paths. Recheck full contact when reducing gravity loads because lower stabilizing weight can increase uplift under the same wind moment.

## Numerical appendix

The embedded Python uses NumPy and SciPy. It extends the Phase VI-C model by solving both foundation rotation axes with the building’s gravity stiffness. The matrix L subtracts the destabilizing moment from direct rotation and the flexible tower response. Modal periods come from the corresponding mass-weighted flexibility. A 5 m rerun changed first periods by less than 0.02% from the 10 m model. This checks numerical resolution only.

```python
import numpy as np
from scipy.sparse import coo_matrix
from scipy.sparse.linalg import splu
def model(Hs,h=10,step=1,web=1,link=1,D=300,radius=None):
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
 offset=np.zeros(2);M=[]; gross=0;ml=0;sec=[]
 for i in range(N):
  z=(i+.5)*h;B,d,r=geometry(z);live=d>0
  ar=np.pi*d*d/4;gross+=ar.sum()*h/6
  m=10.185585e9*h/6000*A/A.sum()*live+20.154972885827636e9*ar*h/(46800*6000)
  m+=.72e9*h/6000*(web-1)*A/A.sum()*live
  if (i+1)*h%60==0:
   R=.42*geometry((i+1)*h)[0];depth=min(30,R*.6);L=np.hypot(R,depth)
   m[1:]+=1.3*3000*8*L*live[1:];ml+=1.3*3000*8*L*live[1:].sum()
  offset+=m@r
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
 g=9.05507849;Z=(np.arange(N)+.5)*h
 R=radius or (220 if D==300 else 160)
 raft=np.pi*R**2*5*3000
 W=g*(M.sum()+raft);q=W/(np.pi*R**2)
 off=g*offset;J=g*(M@Z)
 B=np.zeros((9*(N+1),2))
 for i in range(N):
  for j in range(2):B[9*i+j:9*i+j+10:9,j]+=g*M[i]/2
 B=B[9:];lu=splu(K);U=lu.solve(B);V=lu.solve(F[9:])
 print('mass Mt, raft Mt, W GN, q MPa, offset m, cg z, J TNm, wind fixed',M.sum()/1e9,raft/1e9,W/1e9,q/1e6,offset/M.sum(),M@Z/M.sum(),J/1e12,np.linalg.norm(V[-9:-7],axis=0).reshape(2,-1).max(1))
 def edges(m):return (q+np.array([-1,1])*4*m/np.pi/R**3)/1e6
 print('static first order')
 for c in [0,.01,.03,.05,.1]:
  moment=np.linalg.norm(off)+c*J
  print(c,c*g*M.sum()/1e9,moment/1e12,moment/W,edges(moment))
 for G in [.5,2,10]:
  kr=8*G*1e9*R**3/(3*.75)
  L=kr*np.eye(2)-J*np.eye(2)-B.T@U
  norm=lambda a:np.linalg.norm(a,axis=0)
  tilt=np.linalg.solve(L,off);rot=np.linalg.solve(L,np.array(forces).T.dot(Z) *np.tile(wind.T,2)+B.T@V)
  Y=V[-9:-7]+(1800*np.eye(2)+U[-9:-7])@rot
  print('G',G,'K',kr/1e15,'settle mm',W*.75/(4*G*1e9*R)*1000,'lean m',norm((1800*np.eye(2)+U[-9:-7])@tilt),'wind',norm(Y).reshape(2,-1).max(1),'wind edges',edges(kr*norm(rot+tilt[:,None]).max()))
  for c in [.01,.03,.05]:
   rt=np.linalg.solve(L,(J*np.eye(2)+B.T@U)@wind.T*c)
   m=kr*norm(rt+tilt[:,None]).max()
   print(c,'q',edges(m),'moment',m/1e12)
  if G==2:
   from scipy.linalg import eigh
   Dm=np.zeros((len(B),2*N))
   for i in range(N):
    for j in range(2):
     Dm[9*i+j,2*i+j]=.5
     if i:Dm[9*(i-1)+j,2*i+j]=.5
   C=Dm.T@lu.solve(Dm)
   Rm=Dm.T@U+np.repeat(Z,2)[:,None]*np.tile(np.eye(2),(N,1))
   C+=Rm@np.linalg.solve(L,Rm.T)
   ms=np.sqrt(np.repeat(M,2))
   e,Q=eigh(ms[:,None]*C*ms)
   e=e[::-1];Q=Q[:,::-1]
   part=(Q.T@(ms[:,None]*np.tile(np.eye(2),(N,1))))**2/M.sum()
   print('periods',2*np.pi*np.sqrt(e[:6]),'participation',part[:2].sum(0),part[:6].sum(0))
   for c in [.1]:
    rt=np.linalg.solve(L,(J*np.eye(2)+B.T@U)@wind.T*c)
    print('extreme',edges(kr*norm(rt+tilt[:,None]).max()))
   from scipy.optimize import brentq
   print('threshold',brentq(lambda c:kr*norm(np.linalg.solve(L,(J*np.eye(2)+B.T@U)@wind.T*c)+tilt[:,None]).max()-W*R/4,0,1))
for D in [300,300/(.84+np.sqrt(.32))]:model([1740,1560,1380],web=2,D=D)
for width,mass in [(300,30.34056),(650,142.432),(700,165.187),(900,273.065)]:
 R=width*.75
 W=(mass*1e9+np.pi*R**2*15000)*9.05507849
 print(width, W/1e9,W/np.pi/R**2/1e6,W*R/4/1e12)
for r in [180,190,200,210,220]:model([1740,1560,1380],web=2,D=300/(.84+np.sqrt(.32)),radius=r)
```
