---
title: Phase VI — Wind Loading, Resonance, Sway and Torsion
tags: [nexus-earth, caelion, engineering]
---
# Phase VI — Wind Loading, Resonance, Sway and Torsion

**Unity City • 6,000 m residential test tower • Working study**

Keep the wider 24-column layout for comparison. Rework the lateral frame before adopting this height for occupied construction. Even with full bending stiffness, the wider tower moves approximately 73 m sideways in the uniform 50 m/s case. At 75% bending stiffness the calculation gives 216 m. Large values identify a design problem. They cannot predict an exact displacement after yielding or instability.

This study concerns the experimental tower alone. The Diplomatic District arcologies and Commercial Megacenter have different geometry and require independent models.

## 1. Two frames under the same wind

Use [[Caelion Gravity Correction Addendum — Phases I–V]] and [[Phase IV — Arcology Compression, Tension and Stability]]. Both towers taper from 300 to 120 m, with 24 CM-500 tubes, a 50 m core, 60 m belts and 30 m X-braced panels. Site elevation is provisionally sea level. Gravity is 9.05508 m/s². No gravitic support or active control acts.

|Parameter|Original|Wider|
|---|---:|---:|
|Tube square at base and crown|240 / 96 m|276 / 108 m|
|Operating mass|30.225 Mt|30.341 Mt|
|Base gravity force|273.69 GN|274.74 GN|
|Full bending, gravity multiplier with web shear|1.206|1.548|
|75% bending, gravity multiplier with web shear|0.921|1.186|

The 75% case reduces bending stiffness only. The X braces retain full modeled axial stiffness. The original layout falls below neutral stability at 75%, so no equilibrium sway or vibration period is reported for that case.

## 2. Wind actions

Treat each row as a steady, face-on test. No measured Unity City wind record or return period is assumed. At height z in meters, width B = 300 − 0.03z. Use the corrected dry-air density, a trial drag coefficient of 1.2 and strip force dF = ½ρV² × 1.2B dz. Integrate z dF for direct overturning moment. A TN·m equals 10¹² N·m.

|Speed profile|Base shear, GN|Direct moment, TN·m|Wider full sway, m|Wider 75% sway, m|
|---|---:|---:|---:|---:|
|20 m/s|0.316|0.733|11.7|34.6|
|35 m/s|0.969|2.246|35.9|106.0|
|50 m/s|1.978|4.583|73.3|216.2|
|70 m/s|3.876|8.982|143.6|423.8|
|20 at grade to 70 at crown|1.368|4.655|87.2|257.6|
|Elevated 70 m/s peak|0.876|2.662|43.9|130.3|

The rising profile is linear. The elevated case uses V = 20 + 50 exp[−((z−3500)/750)²] m/s. The rising profile puts less total force on the tower than uniform 50 m/s, yet produces about 19% more crown motion. Its force acts higher up.

**Direction sensitivity.** A square seen corner-on presents √2 times the width. Holding the trial drag coefficient fixed would raise the 50 m/s direct moment to 6.48 TN·m. This is a projected-area comparison only. Corner separation changes actual drag, lift and torque.

## 3. Why the tower moves

As the structure leans, its own weight acts through the horizontal displacement. This additional overturning effect is often called P–Δ. The following comparison holds wind and member stiffness fixed at 50 m/s.

|Frame|Without P–Δ, m|With P–Δ, m|Amplification|Total base moment, TN·m|
|---|---:|---:|---:|---:|
|Original, full|33.0|196.1|5.94×|20.13|
|Wider, full|25.7|73.3|2.85×|10.66|
|Wider, 75%|33.4|216.2|6.47×|21.72|

The wider, full-stiffness frame cuts displacement by 63% relative to the original. Its remaining 73.3 m is about 1.22% of height. A trial project target of H/500 would allow 12 m. That illustrative target is a comparison tool, not an adopted Compact standard.

**Connection to Phase IV.** At 50 m/s, the wider 75% case gives about 21.72 TN·m. Spreading that moment across the full ideal section (I ≈ 4.64 million m⁴, outer fiber 143 m) gives roughly 670 MPa bending stress. Adding the 657 MPa gravity mean gives about 1,327 MPa on the compressed edge and slight tension on the opposite edge. Actual stress redistribution at reduced stiffness is unknown. The 1,500 MPa material screen alone cannot establish habitability or connection capacity.

## 4. Resonance and storm duration

|Frame|First sway period|Second|Third|
|---|---:|---:|---:|
|Original, full|273.6 s|31.9 s|14.0 s|
|Wider, full|168.5 s|28.6 s|12.9 s|
|Wider, 75%|287.9 s|32.1 s|14.0 s|

These are undamped periods about the gravity-loaded upright state. The first wider-frame cycle lasts roughly 2.8–4.8 minutes. Static displacement does not give occupant acceleration.

For an illustrative Strouhal number of 0.12, local shedding frequency is 0.12V/B. At 50 m/s the 300–120 m taper spans periods of 50–20 s. This overlaps the second sway mode in both wider cases. The matching widths are about 172 and 192 m respectively, near 4.27 and 3.58 km elevation. The taper spreads shedding frequencies along the tower. Frequency overlap alone cannot establish coherent excitation or lock-in.

At an assumed 2% modal damping, the wider 75% first-mode free vibration envelope takes about 38 minutes to fall to 1/e of its initial amplitude. A sustained, exactly resonant sinusoidal force would have an ideal steady amplification of 25 relative to the static response to that same oscillatory force. Never apply that factor to the mean wind table. Storm travel speed, local gust speed and crosswind coherence are separate inputs.

## 5. Torsion

Apply a trial eccentricity of 5% of local exterior width, consistently on one side. The 50 m/s case gives 22.79 GN·m of base torque. Perfectly centered face-on drag gives zero torque in this symmetric model.

|Frame|Static crown rotation|Crown corner displacement due to twist|
|---|---:|---:|
|Original|0.0781°|116 mm|
|Wider|0.0568°|84 mm|

For the wider frame, doubling eccentricity doubles static twist. At 70 m/s and 5% eccentricity, twist rises to 0.111° and corner motion to 165 mm. Estimated first torsion period is about 16.4 s using uniform square floor mass and the idealized brace tube. At 70 m/s the illustrative shedding band spans 14.3–35.7 s, including this period. Test asymmetric gusts and torsional excitation separately. The small static twist cannot rule out dynamic torsion.

## 6. Calculation and limitations

Use 400 strips of 15 m. Distribute frame mass uniformly and remaining mass by local floor area. The Phase IV bending stiffness uses 450 GPa and the core plus 24 tube section. Add shear deformation of two parallel braced faces with six bays per face, two engaged diagonals per bay, area 0.60 m², modulus 350 GPa. For tube-square side s, bay b = s/6 and rise a = 30 m, shear rigidity S = 24EA b²a/(b²+a²)^(3/2). Torsional rigidity is approximated by S s²/2. The core contributes bending but no separate shear or torsion credit. Core walls, connections, floor diaphragms, belt flexibility and façade interaction require a detailed model.

The embedded calculation assembles bending and shear compliance in series. It subtracts gravity stiffness before solving steady displacement and modes. Comparing 200 and 400 strips changed the three stable uniform 50 m/s crown results by under 0.03%. This checks discretization alone.

Base fixity is ideal. No aerodynamic damping, spatial turbulence spectra, neighboring tower interference, structural yielding, large-rotation response or soil flexibility is resolved. Treat the results as fictional engineering comparisons. [CTBUH background on tapered towers and crosswind behavior](https://global.ctbuh.org/resources/papers/download/1951-tapered-profile-and-structural-design-of-supertall-buildings.pdf).

## 7. Design decision

1. Keep the wider perimeter and compare a wider base, stiffer bracing and a shorter tower with recalculated mass. Preserve the 6 km case as a control.
2. In Phase VII include foundation rotation. The fixed-base case already shows excessive motion against the trial target.
3. In Phase VIII distinguish permanent restoring forces from vibration damping. Damping can reduce oscillation but cannot remove steady wind lean. Check loss of power independently.
4. Before choosing an occupied height, resolve local weather, crosswind forcing, nonlinear behavior, floor acceleration and service movements at lifts, bridges and pressure seals.

## Reproducible calculation

Python with NumPy and SciPy. SI units. Output columns are base force in GN, direct moment in TN·m, crown displacement in meters, total moment in TN·m, torque in GN·m, twist in degrees and corner displacement in meters.

```python
import numpy as np
from scipy.linalg import eigh, solve
from math import pi,sqrt
g=9.055078485687904
A=4.75*pi
def atm(z):
 T=288.15-.0065*z
 p=108000*(T/288.15)**(g/(287.05*.0065))
 return T,p,p/(287.05*T)
def run(N,wide,eta,shear=False):
 h=6000/N;x=(np.arange(N)+.5)/N;z=x*6000;B=300-180*x;s=276-168*x if wide else 240-144*x
 mass=(30.340557885827636 if wide else 30.22489279652284)*1e9;fr=(10.185585 if wide else 10.06992)*1e9
 M=fr/N+(mass-fr)*B**2/sum(B**2)
 rev=lambda a:a[::-1].cumsum()[::-1]
 P=g*(rev(M)-M/2)
 I=A*(11.3125*24+(3+2*sum((i/6-.5)**2 for i in range(6)))*s*s)+60*50**2/6
 EI=450e9*I*eta
 k=np.r_[2*EI[0],(EI[:-1]+EI[1:])/2]/h
 K=np.diag(k+np.r_[k[1:],0])-np.diag(k[1:],1)-np.diag(k[1:],-1)
 b=s/6;S=24*350e9*.6*b**2*30/(b*b+900)**1.5
 if shear:K=solve(np.minimum.outer(np.cumsum(1/k),np.cumsum(1/k))+np.diag(1/S/h),np.eye(N),assume_a='pos')
 H=K-np.diag(P*h)
 U=h*(np.tril(np.ones((N,N)))-np.eye(N)/2)
 MM=U.T@(M[:,None]*U)
 lam=eigh(K,np.diag(P*h),subset_by_index=[0,0])[0][0]
 if lam<1:return lam
 eig,V=eigh(H,MM,subset_by_index=[0,2])
 T=2*np.pi/np.sqrt(eig)
 rho=np.array([atm(j)[2] for j in z])
 winds=[20,35,50,70,20+50*x,20+50*np.exp(-((z-3500)/750)**2)]
 F=np.array([.5*rho*1.2*B*h*v**2 for v in winds]).T
 u=solve(H,U.T@F,assume_a='pos')
 y=h*u.sum(0);m0=z@F;Mt=k[0]*u[0] if not shear else m0+M*g@(U@u)
 torque=F.T@(.05*B)
 twist=np.array([sum((rev(t)-t/2)*h/(S*s**2/2)) for t in (.05*B[:,None]*F).T])
 if N==400 and wide and eta==.75:
  print("mode1 at 50",h*V[:,0].sum()*(V[:,0]@U.T@F[:,2])/eig[0]); print("torsion T",2*pi/sqrt(eigh(np.diag(np.r_[2*S[0]*s[0]**2/2,S[1:]*s[1:]**2/2]/h+np.r_[S[1:]*s[1:]**2/2,0]/h)-np.diag(S[1:]*s[1:]**2/2/h,1)-np.diag(S[1:]*s[1:]**2/2/h,-1),np.diag(M*B**2/6),subset_by_index=[0,0])[0][0]))
 return lam,T,np.array([F.sum(0)/1e9,m0/1e12,y,Mt/1e12,torque/1e9,twist*180/pi,twist*60*sqrt(2)]).T
for wide in (False,True):
 for eta in (1,.75):
  print(wide,eta,run(400,wide,eta,True))
```
