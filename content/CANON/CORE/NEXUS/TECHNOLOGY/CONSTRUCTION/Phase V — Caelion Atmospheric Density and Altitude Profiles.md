# Phase V — Caelion Atmospheric Density and Altitude Profiles

**Unity City • Atmospheric working model for Phase VI • Proposed numerical inputs**

At the Megacenter dome the reference atmosphere gives 70.13 kPa at −8.4 °C. At the 6 km arcology crown it gives 51.46 kPa at −24 °C. Carry separate pressure zones for the crown and upper public spaces into architectural studies. Keep exterior pressure, indoor pressure targets and wind loading as separate quantities.

## Canon and open parameters

[CAE-001 Caelion](https://docs.google.com/document/d/1Bxp2udUOMBpGMYGaB79DP-vi8KznQlGq/edit) specifies 0.97 g, a 26-hour day, 23° tilt, slightly denser air and increased oxygen availability. [CAE-006 Climate and Weather Systems of Caelion](https://docs.google.com/document/d/10r1F91Dp1Qrum306ER8uLSqaIj-o-xDs/edit) places Unity City in a temperate four-season region. It describes midlatitude westerlies, jet streams and large, slower-moving storms. A storm’s translation speed does not determine its gust speed. Use westerly flow as a first direction to test alongside other bearings.

**Continuity note.** CAE-001 also gives 1.20 Earth masses and 1.14 Earth radii. The ratio 1.20/1.14² implies 0.923 g under simple spherical gravity. Retain 0.97 g throughout this study and prior structural calculations. Holding radius fixed would imply about 1.261 Earth masses. No source record has been changed.

## Proposed reference atmosphere

|Input|Working value|Reason|
|---|---|---|
|City base elevation|0 m relative to mean sea level|Placeholder until site elevation is established|
|Sea-level pressure|108 kPa|Gives about 6.6% greater density than Earth standard sea level at 15 °C|
|Dry gas composition by volume|78.08% nitrogen, 20.95% oxygen, 0.93% argon, 0.04% remaining gases|Earth-like mix isolates the effect of pressure|
|Gravity|9.512 m/s²|Same rounded value as the tower studies|
|Specific gas constant|287.05 J/(kg·K)|Dry-air approximation|
|Sea-level temperature|15 °C|Temperate reference case|
|0–11 km|−6.5 °C/km|Assumed tropospheric lapse rate|
|11–20 km|−56.5 °C|Isothermal layer beginning at proposed tropopause|
|20–25 km|+1 °C/km|Illustrative lower-stratosphere warming|

The pressure and temperature layers use an [Earth-style atmospheric model](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/earth-atmosphere-equation-english/) adapted to the proposed inputs. Atmospheric boundaries are provisional. Pressure declines continuously through the tropopause. The model omits humidity, inversions, weather fronts, latitude and variation in gravity with height.

For each layer start with pressure p₀, absolute temperature T₀, lapse b in K/m and height increment h in meters. Carry the final state into the next layer.

- T = T₀ + bh.
- For nonzero b, p = p₀(T/T₀)^(−g/(Rb)).
- For zero b, p = p₀ exp(−gh/(RT₀)).
- Density ρ = p/(RT) using pascals and kelvin. Dry oxygen partial pressure = 0.2095p.
- Dynamic pressure q = ½ρV². The 50 m/s column holds speed fixed to isolate density effects.

## Reference profile

|Elevation, m|External °C|Pressure, kPa|Density, kg/m³|Dry O₂, kPa|q at 50 m/s, kPa|
|---:|---:|---:|---:|---:|---:|
|0|15.00|108.00|1.3057|22.63|1.632|
|500|11.75|101.93|1.2464|21.35|1.558|
|1,000|8.50|96.14|1.1892|20.14|1.486|
|1,400|5.90|91.70|1.1448|19.21|1.431|
|1,500|5.25|90.62|1.1339|18.98|1.417|
|1,800|3.30|87.43|1.1017|18.32|1.377|
|2,000|2.00|85.35|1.0807|17.88|1.351|
|2,400|-0.60|81.32|1.0394|17.04|1.299|
|3,000|-4.50|75.56|0.9798|15.83|1.225|
|3,480|-7.62|71.19|0.9340|14.91|1.168|
|3,600|-8.40|70.13|0.9228|14.69|1.154|
|4,000|-11.00|66.69|0.8862|13.97|1.108|
|4,500|-14.25|62.58|0.8421|13.11|1.053|
|5,000|-17.50|58.68|0.7996|12.29|0.999|
|5,400|-20.10|55.70|0.7668|11.67|0.958|
|6,000|-24.00|51.46|0.7195|10.78|0.899|
|7,000|-30.50|44.97|0.6456|9.42|0.807|
|8,000|-37.00|39.16|0.5776|8.20|0.722|
|9,000|-43.50|33.96|0.5152|7.12|0.644|
|10,000|-50.00|29.34|0.4580|6.15|0.573|
|11,000|-56.50|25.23|0.4058|5.29|0.507|
|12,000|-56.50|21.65|0.3482|4.54|0.435|
|13,000|-56.50|18.58|0.2988|3.89|0.374|
|14,000|-56.50|15.95|0.2564|3.34|0.321|
|15,000|-56.50|13.69|0.2201|2.87|0.275|
|16,000|-56.50|11.74|0.1889|2.46|0.236|
|17,000|-56.50|10.08|0.1621|2.11|0.203|
|18,000|-56.50|8.65|0.1391|1.81|0.174|
|19,000|-56.50|7.42|0.1194|1.56|0.149|
|20,000|-56.50|6.37|0.1024|1.33|0.128|
|21,000|-55.50|5.47|0.0875|1.15|0.109|
|22,000|-54.50|4.70|0.0749|0.98|0.094|
|23,000|-53.50|4.04|0.0641|0.85|0.080|
|24,000|-52.50|3.47|0.0549|0.73|0.069|
|25,000|-51.50|2.99|0.0470|0.63|0.059|

## Pressure zones and outdoor access

The 1.4–2.0 km Diplomatic District roofs span 91.70–85.35 kPa. Preserve the open garden concepts for further study of local wind, frost and exposure. At the Megacenter distinguish the last structural level at 3,480 m from the dome apex at 3,600 m. The 120 m rise costs another 1.06 kPa.

Use 85 kPa as an illustrative indoor pressure for comparing enclosure loads. This approximates the outdoor pressure at 2 km. It is a calculation case, with occupant requirements still open. Values below compare local indoor setpoints at each elevation independently.

|Location|Outside, kPa|Outward Δp at 85 kPa|Outward Δp at 108 kPa|
|---|---:|---:|---:|
|Megacenter L580|71.19|13.81|36.81|
|Dome apex|70.13|14.87|37.87|
|Arcology crown|51.46|33.54|56.54|

At the dome apex, an 85 kPa interior imposes roughly 14.9 kN outward on each square meter before wind. At the crown the corresponding force is 33.5 kN/m². Evaluate enclosed occupied terraces and pressure-separated lift lobbies before committing the full dome to a pressure-bearing role. On the 6 km tower, model vertical pressure gradients in elevator shafts and atria. Never apply the crown differential uniformly down the entire façade.

## Sensitivity to seasons and location

The following trial profiles vary surface temperature while holding 108 kPa and the same lapse schedule. They shift the entire temperature profile together, exaggerating seasonal differences aloft. They are sensitivity tests rather than forecasts.

|Starting °C|Height, m|External °C|Pressure, kPa|Density, kg/m³|
|---:|---:|---:|---:|---:|
|0|0|0.0|108.00|1.3774|
|0|3600|-23.4|68.41|0.9543|
|0|6000|-39.0|49.24|0.7326|
|15|0|15.0|108.00|1.3057|
|15|3600|-8.4|70.13|0.9228|
|15|6000|-24.0|51.46|0.7195|
|30|0|30.0|108.00|1.2411|
|30|3600|6.6|71.71|0.8930|
|30|6000|-9.0|53.52|0.7059|

At unchanged temperature all pressures and densities scale directly with the reference pressure. A 104–112 kPa sea-level sweep changes the profile by ±3.7%. If the city sits 500 m above sea level, use 4,100 m for the dome and 6,500 m for the crown. Their pressures become 65.85 and 48.13 kPa respectively.

## Wind inputs for Phase VI

No numerical wind climatology was established in the records reviewed. These local speeds are independent engineering test values. They have no assigned return period, averaging duration or storm classification.

|Location|20 m/s|35 m/s|50 m/s|70 m/s|
|---|---:|---:|---:|---:|
|0 m|0.261|0.800|1.632|3.199|
|1400 m|0.229|0.701|1.431|2.805|
|2000 m|0.216|0.662|1.351|2.648|
|3480 m|0.187|0.572|1.168|2.288|
|3600 m|0.185|0.565|1.154|2.261|
|6000 m|0.144|0.441|0.899|1.763|
|10000 m|0.092|0.281|0.573|1.122|
|25000 m|0.009|0.029|0.059|0.115|

All entries are dynamic pressure in kPa. A 50 m/s wind at grade gives the same q as approximately 67.4 m/s at the 6 km crown. Even identical local pressure produces different overturning effects with elevation.

For the two 24-column arrangements in [[Phase IV — Arcology Compression, Tension and Stability]], keep the same 300–120 m exterior taper and density profile. Compute strip force as q times drag coefficient, projected width and strip height. Sum each strip force times height above the foundation for the overturning moment. Use elevation above sea level for density and height above grade for leverage. Vary direction, vertical shear, gust duration and crosswind response separately. Include a localized elevated wind maximum. The previous gravity stability ratios provide no direct wind rating.

**Open decisions.** Establish site elevation, measured wind profiles, storm duration and direction, pressure zoning, local surface coefficients and aerodynamic response before assigning design loads.
