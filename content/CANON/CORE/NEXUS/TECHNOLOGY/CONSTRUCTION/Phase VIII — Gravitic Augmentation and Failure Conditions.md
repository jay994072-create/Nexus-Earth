---
title: Gravitic Augmentation and Failure Conditions
phase: VIII
status: Engineering study
tags: [nexus-earth, caelion, engineering, gravitic-systems]
---
# Phase VIII — Gravitic Augmentation and Failure Conditions

**Working recommendation.** Carry a 750 m square base forward for the experimental 6 km tower. Retain the 700 m design as a lighter alternative for firmer sites. For the staggered Tri-Petal, keep the passive double-web frame and investigate lateral control at the transfer bands. Leave sustained vertical relief off in the residential reference designs.

The 750 m alternative is the smallest width tested that remains within the 12 m displacement comparison line through abrupt loss of lateral assistance on all three trial ground profiles. It adds about 24.44 million tonnes to the 700 m tower. Settlement, occupant acceleration, member loads, field interaction and foundation strength remain open.

## 1. Technology boundary

[TECH-MGS-001 Miniaturized Gravitic Systems](https://docs.google.com/document/d/1m4jkzhe-vXeqGkIOaVYdqlg3-yEbsL7c/edit) describes localized gravity redirection, effective weight and inertia changes, industrial lift, backup reserves and controlled shutdowns. It also describes high energy demand, interference and declining efficiency at large scales. The building-scale network below is a proposed extension. The record supplies no continuous force rating, energy law or guaranteed field selectivity.

|Mode|What the calculation changes|What remains fixed|
|---|---|---|
|Passive|Fields off|Frame, bracing and ordinary passive damping|
|Vertical assistance|A fraction of tower weight is supported externally at each level|Physical mass, rotational inertia, raft weight, air pressure and wind|
|Lateral assistance|An opposing force follows each wind strip|Gravity and physical mass|
|Active damping|Force opposes motion|Steady wind displacement remains unchanged if velocity is zero|
|Inertial modification|Reserved for later testing|No credit in any numerical result|

For vertical assistance the reaction must bypass the raft. If generators push against other parts of the same building, the net reaction stays in the foundation. Similarly, a building cannot produce net lateral force with an internal actuator alone. The model asks how much external field force would be needed. It does not establish that a device can supply it or confine its gradient to the structure. Occupied spaces, water systems, vehicles and neighboring gates require field-interference checks.

## 2. The Tri-Petal foundation tradeoff

Use [[Phase VII — Foundations, Geology and Seismic Resistance]], [[CAE-007 — Geology and Tectonic Structure of Caelion]] and the corrected 9.05508 m/s² gravity. The 1,800 m core has 1,740, 1,560 and 1,380 m petals. Ground shear modulus is a trial 2 GPa. The larger 421.7 m envelope has a 440 m raft. The compact 300 m envelope uses the preferred 400 m raft.

Each row uses 70 m/s steady separate exposure for sway. Minimum edge pressure uses the most adverse value across both exposure models and all 360 directions. The last column is the separate horizontal inertia test from Phase VII, expressed as a fraction of the original tower weight. It is not a predicted earthquake acceleration.

|Design|Vertical relief|Raft force, GN|Wind sway, m|Minimum edge, MPa|First contact loss|
|---|---:|---:|---:|---:|---:|
|Wide|0%|86.52|2.816|0.346|9.70%|
|Wide|10%|79.94|2.803|0.306|9.01%|
|Wide|20%|73.35|2.791|0.267|8.32%|
|Wide|40%|60.17|2.765|0.189|6.91%|
|Compact|0%|63.87|3.286|0.306|8.78%|
|Compact|10%|59.19|3.267|0.272|8.18%|
|Compact|20%|54.51|3.249|0.238|7.58%|
|Compact|40%|45.15|3.212|0.169|6.37%|

The compact tower needs **9.36 GN upward** to unload 20% of its above-ground weight. Crown movement falls by about 38 mm. Countering 20% of separate-exposure wind instead requires about **0.325 GN sideways** and reduces the same displacement by 657 mm. Force does not determine electrical power without a field efficiency model.

Reduced weight decreases the restoring moment available at the ground interface. With inertia unchanged, the seismic test force stays the same. First loss of compression is a trigger for a tension-anchor analysis, not a prediction of foundation failure. This is a reason to avoid automatically engaging vertical relief during tremors.

## 3. What happens at six kilometers?

The following square towers use the Phase VI-A scaled frames, 40% crown-to-base width ratio, 75% bending stiffness, web shear and fixed bases. Results are crown movement in meters at 70 m/s. The trial H/500 line is 12 m.

|Base width|Passive|10% vertical|20% vertical|40% vertical|20% lateral alone|
|---|---:|---:|---:|---:|---:|
|300 m|423.87|275.21|203.56|133.64|339.09|
|600 m|14.19|13.69|13.23|12.39|11.35|
|650 m|11.50|11.14|10.81|10.19|9.20|
|700 m|9.63|9.35|9.10|8.62|7.70|
|900 m|5.96|5.81|5.67|5.41|4.77|

The 300 m tower is outside the useful small-deflection range. Its numbers diagnose sensitivity. The 600 m tower looks acceptable while lateral assistance operates and misses the line once it stops. Do not use that powered result as a passive design allowance.

At 700 m width the first fixed-base period shifts from 68.82 s to 66.92 s under 20% vertical assistance. A damping controller must follow that change. Raising a trial modal damping ratio from 2% to 5% would reduce ideal steady resonant magnification from 25 to 10 for the same small sinusoidal forcing. It would not remove steady lean. No measured gust spectrum or active damper rating is assumed.

## 4. Generator loss during a storm

Start at steady equilibrium with 20% external lateral counterforce and zero vertical assistance. Hold the 70 m/s wind fixed. Remove that opposing force instantly or let it fall linearly over the stated time. Use 40 lateral modes, 2% passive damping, 0.05 s samples and a 250 s response window. These are separate trials. A true blackout receives no credit for a controlled ramp.

### Ground interaction and abrupt loss

Use the Phase VII trial disk diameter of 1.5 times the base width, Poisson ratio 0.25 and a massless rotational spring. The first three response columns give 2 GPa results. The last two repeat sudden loss on softer and stiffer ground. Values are meters.

|Base|Powered|Passive equilibrium|Sudden loss, 2 GPa|Sudden loss, 0.5 GPa|Sudden loss, 10 GPa|
|---|---:|---:|---:|---:|---:|
|650 m|9.39|11.74|14.03|14.96|13.79|
|700 m|7.87|9.83|11.71|12.48|11.51|
|750 m|6.77|8.46|10.04|10.70|9.87|
|800 m|5.95|7.44|8.84|9.38|8.70|
|900 m|4.86|6.08|7.24|7.64|7.13|

![Shutdown time histories on the 0.5 GPa ground case](Phase-VIII-Shutdown-Response.png)

### Controlled withdrawal at 2 GPa

|Base|Immediate|30 s ramp|60 s ramp|120 s ramp|
|---|---:|---:|---:|---:|
|650 m|14.03|13.51|12.21|12.13|
|700 m|11.71|11.28|10.13|10.09|
|750 m|10.04|9.68|8.65|8.63|

**Why the peak exceeds passive sway.** The existing lean is too small to balance the wind after the field vanishes. The tower accelerates toward its passive equilibrium and overshoots. A gradual loss damps this transition. A 60 s ramp is a useful reserve-power test, not a universal shutdown rule.

### Partial loss and asymmetric failure

For the 750 m case at 2 GPa, compare equal independently fed groups distributed throughout the tower. With the same linear model, loss of a fraction of the counterforce scales the departure from the powered equilibrium by that fraction.

|Active service lost|Wind countered afterward|New steady position|First-window peak|
|---|---:|---:|---:|
|None|20%|6.77 m|6.77 m|
|One of four groups|15%|7.19 m|7.59 m|
|Two of four groups|10%|7.61 m|8.40 m|
|All four groups|0%|8.46 m|10.04 m|

This result requires spatially interleaved groups. Losing every unit in one petal or on one façade can introduce torque. For example, loss of a 100 MN lateral resultant at a 100 m perpendicular offset adds 10 GN·m of unbalanced torque. A one-sided loss of vertical lift introduces an overturning moment instead. Recompute local joint reactions before transferring support to another sector. No asymmetric transient has been certified by the symmetric model.

### Vertical field collapse

If a fraction r of tower weight is supported and lift disappears, the static vertical load becomes 1/(1−r) times the supported load. Losing 20% relief raises the current tower reaction by 25%. Losing 40% raises it by 66.7%. In an undamped single vertical spring starting at rest, an instantaneous step can produce a first peak of (1+r) times ordinary tower weight. For the compact tower at 20% relief, this example gives 56.16 GN tower reaction, plus the unchanged 17.07 GN raft weight. A distributed tower needs a separate vertical wave and joint model. This illustration is not a maximum bound.

## 5. Proposed Compact installation

Use the established 60 m belt levels as access and instrumentation points. The 6 km tower has 100 such elevations. The Tri-Petal core has 30, with 29, 26 and 23 potential radial connections to the three petals. These counts describe locations, not individual generator ratings.

- **Local stations.** Place opposing generator groups near structurally verified nodes. Measure relative displacement, acceleration, joint strain, field leakage, raft pressure and generator temperature.
- **Independent power.** Distribute four interleaved feeds across heights and faces. Separate primary, reserve and black-start controls. Keep elevator recovery and emergency lighting independent of field control.
- **Normal operation.** Leave vertical assistance off. Use measured feedback for damping. Add steady counterforce only inside validated power, field and footing limits.
- **Partial failure.** Check commanded against measured force. Shed matched pairs when asymmetric commands would increase torque. Keep local isolation available if central communications fail.
- **Reserve operation.** Test a gradual return to passive equilibrium. Stop transferring load if measured joint or foundation reactions exceed the validated operating envelope.
- **Blackout.** Assume zero field output. The passive frame, anchors and joints carry the loads. Inspect link bands, lift guides, bridge joints, field equipment and raft contact before restart. Restore balanced groups incrementally.
- **Common-cause failures.** Test sensor bias, runaway or reversed force, power-bus faults, field interference and an earthquake during shutdown separately. The present outage test covers vanishing output only.

At 750 m width, the 70 m/s strip model gives approximately 9.69 GN wind force. A 20% command therefore requires 1.94 GN of distributed lateral force, averaging 19.4 MN per belt if spread equally. Actual commands follow local pressure and lever arm. At Caelion gravity the average equals the weight of about 2,140 tonnes. The technology record mentions multi-thousand-tonne industrial applications but does not demonstrate continuous lateral operation at this scale.

Set reserve energy from the integral of measured electrical demand over shutdown time, with conversion losses, cooling, independent controls and degraded storage included. Do not infer megawatts, endurance or generator count from the force figures.

## 6. Revised height comparison

These are approximate fixed-base intersections with the H/500 line under uniform 70 m/s steady wind, rounded to 10 m. All dimensions except height follow the Phase VI-A scaling model. They exclude outage transients, foundation rotation and strength checks.

|Square base|Passive height|20% vertical assistance|20% lateral assistance|
|---|---:|---:|---:|
|300 m|2,850 m|2,870 m|3,090 m|
|600 m|5,660 m|5,790 m|6,110 m|
|650 m|6,090 m|6,250 m|6,580 m|
|700 m|6,520 m|6,700 m|7,030 m|
|900 m|8,080 m|8,410 m|8,700 m|

Use these as comparison points, never as construction limits. They give no support for a 15–25 km inhabited spire. The 3,600 m Commercial Megacenter requires a separate stepped-pyramid model.

## 7. Phase IX handoff

Evaluate transit, usable area and population for the compact Tri-Petal and the 700 and 750 m base alternatives. Preserve the 750 m option as the outage reference. Resolve generator envelope, continuous output, forced cooling, mass, field exclusion distances and independent reserve capacity before assigning occupied floors. The above-ground mass comparison excludes new equipment. The wider base also increases foundation mass and excavation.

## Reproducible appendix

Python with NumPy and SciPy. The Tri-Petal routine uses a weight-equivalent mass array solely for the gravity stiffness and reactions. The inertia test divides out the relief fraction. It does not use the reduced array as physical inertia. Square tower modes use the original mass. The loss calculation superposes damped modal step responses and averages delayed steps for a linear ramp. Ground modulus G is entered in GPa. Zero selects a fixed base.

```python
import numpy as np
from scipy.sparse import coo_matrix
from scipy.sparse.linalg import splu
def model(Hs,h=10,step=1,web=1,link=1,D=300,radius=None,relief=0):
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
 M=np.array(M)*(1-relief);offset*=1-relief;P=9.05507849*(M[::-1].cumsum()[::-1]-.5*M)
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
 def edges(m):return (q+np.array([-1,1])*4*m/np.pi/R**3)/1e6
 for G in [2]:
  kr=8*G*1e9*R**3/(3*.75)
  L=kr*np.eye(2)-J*np.eye(2)-B.T@U
  norm=lambda a:np.linalg.norm(a,axis=0)
  tilt=np.linalg.solve(L,off);rot=np.linalg.solve(L,np.array(forces).T.dot(Z) *np.tile(wind.T,2)+B.T@V)
  Y=V[-9:-7]+(1800*np.eye(2)+U[-9:-7])@rot

  moment=kr*norm(rot+tilt[:,None]).max()
  from scipy.optimize import brentq
  threshold=brentq(lambda c:kr*norm(np.linalg.solve(L,(J*np.eye(2)+B.T@U)@wind.T*c/(1-relief))+tilt[:,None]).max()-W*R/4,0,1)
  return np.array([W/1e9,norm(Y).max(),q/1e6,edges(moment)[0],threshold,np.sum(forces,axis=0).max()/1e9])
from math import pi
import numpy as np
from scipy.linalg import eigh,solve
A=4.75*pi
g=9.055078485687904
def atm(z):
 T=288.15-.0065*z
 return T,0,108000*(T/288.15)**(g/(287.05*.0065))/(287.05*T)
def test(H,W,relief=0,loss=False,G=0,shape='Square',cores=3,eta=.75,N=240):
 h=H/N;x=(np.arange(N)+.5)/N;z=x*H;scale=W/300
 d={'Square':1-.6*x,'Cone':1-.6*x,'Leaf':1-.6*x**3,'Spiral':1-.42*x,'Petal':1-.5*x**2,'Hourglass':1-.16*x-1.2*x*(1-x)}[shape]
 B=W*d;ring=shape!='Square'
 area=B**2*(pi/4 if ring else 1)
 fr=10.185585e9*H/6000*scale**2
 M=fr/N+20.154972885827636e9*area*h/(46800*6000)
 rev=lambda a:a[::-1].cumsum()[::-1]
 P=(1-relief)*g*(rev(M)-M/2)
 s=W*(.933333333*d-.013333333)
 b=s/6
 I=A*(11.3125*24*scale**2+(3+2*sum((i/6-.5)**2 for i in range(6)))*s*s)+60*(50*scale)**2/6
 if ring:
  r=.45*B
  b=2*r*np.sin(pi/24)
  I=24*A*(11.3125*scale**2+r*r/2)+(60/cores)*(.225*B)**2*sum(np.sin(2*pi*np.arange(cores)/cores)**2)
 EI=450e9*I*eta*scale**2
 k=np.r_[2*EI[0],(EI[1:]+EI[:-1])/2]/h
 S=24*350e9*.6*scale**2*b**2*30/(b*b+900)**1.5
 c=np.cumsum(1/k)+(3*.75/(8*G*1e9*(.75*W)**3) if G else 0)
 K=solve(np.minimum.outer(c,c)+np.diag(1/S/h),np.eye(N),assume_a='pos')
 U=h*(np.tril(np.ones((N,N)))-np.eye(N)/2)
 lam=eigh(K,np.diag(P*h),subset_by_index=[0,0])[0][0]
 rho=np.array([atm(j)[2] for j in z])
 F=np.array([.5*rho*1.2*B*h*v**2 for v in [50,70,20+50*x]]).T
 y=h*solve(K-np.diag(P*h),U.T@F,assume_a='pos').sum(0)

 J=K-np.diag(P*h)
 if loss:
  E,V=eigh(J,U.T@(M[:,None]*U),subset_by_index=[0,39])
  omega=np.sqrt(E);zeta=.02;wd=omega*np.sqrt(1-zeta*zeta)
  modal=h*V.sum(0)*(V.T@(U.T@F[:,1]))/E
  dt=.05;time=np.arange(0,250,dt)
  response=modal@(np.exp(-np.outer(zeta*omega,time))*(np.cos(np.outer(wd,time))+zeta/np.sqrt(1-zeta*zeta)*np.sin(np.outer(wd,time))))
  out=[]
  for ramp in [0,30,60,120]:
   mov=response if not ramp else np.convolve(np.r_[np.full(int(ramp/dt)-1,modal.sum()),response],np.ones(int(ramp/dt))*dt/ramp,'valid')
   out.append(round(float(y[1]-.2*mov.min()),3))
  return out,modal.sum()/y[1]
 eig=eigh(J,U.T@(M[:,None]*U),subset_by_index=[0,0])[0][0]
 return np.array([M.sum()/1e9,lam,y[1],F[:,1].sum()/1e9,2*pi/np.sqrt(eig)])
for D,R in [(300,220),(300/(.84+np.sqrt(.32)),200)]:
 for r in [0,.1,.2,.4]:
  print('petal',R,r,model([1740,1560,1380],D=D,radius=R,web=2,relief=r).round(5))
for W in [300,600,650,700,900]:
 for r in [0,.1,.2,.4]:
  print('square',W,r,test(6000,W,r).round(4))
from scipy.optimize import brentq
for w in (300,600,650,700,900):
 for r,f in [(0,0),(.2,0),(0,.2)]:
  def limit(h):return (1-f)*test(h,w,r,N=120)[2]-h/500
  print('height',w,r,f,round(brentq(limit,1200,(6000 if w==300 else 9500))))

for w in [600,650,700]:print('loss',w,test(6000,w,loss=True))
for w in (650,700,750,800,900):
 for G in [.5,2,10]:
  print('rock',w,G,test(6000,w,G=G)[2],test(6000,w,G=G,loss=True))
```
