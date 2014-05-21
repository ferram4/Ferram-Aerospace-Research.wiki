# Terms and Symbols (Under Construction)
Below is a list of the terms and symbols used in Ferram Aerospace Research (FAR), with a general description of what each one is.

## Coordinate System
FAR uses a standard airplane coordinate system, with an origin at the aircraft center of mass, a X (Roll) axis coming out of the nose of the aircraft, a Y (Pitch) axis coming out of the right wing, and a Z (Yaw) axis coming out of the bottom of the aircraft.

![](http://i1323.photobucket.com/albums/u593/DresCroffgrin/FAR%20Guide%20Pictures/CoordinateSystem_zps92a69327.png)

## General Terms
* M: Mach Number
   - The vehicle's current velocity divided by the local speed of sound
* α: Angle of Attack
   - The angle between the mean chord of the wing and the free-stream velocity
* β: Sideslip Angle
   - The angle between the center line of the airplane or rocket and the free-stream velocity in the lateral plane
* u: Forward Velocity
* w: Vertical Velocity
* v: Lateral Velocity / Total Velocity
   - 'v' is used to denote the lateral velocity and the total velocity (the magnitude of the vector formed with the u, v, and w components). To determine what 'v' represents at any given time, one must use context. In FAR, however, 'v' usually refers to total velocity, and instances where lateral velocity is required are usually handled with β.
* q: Pitch Rate
* p: Roll Rate
* r: Yaw Rate
* L: Lift / Rolling Moment
   - The symbol 'L' is used to represent both lift and rolling moment. To determine what 'L' represents at any given time, one must use context. For longitudinal performance, 'L' typically represents lift. For lateral performance, 'L' typically represents rolling moment.
* D: Drag
* Y: Sideforce
* M: Pitching Moment
* N: Yawing Moment
* X: Net force in the X-direction
* Y: Net force in the Y-direction
* Z: Net force in the Z-direction

## Coefficients
* CL: Lift Coefficient
* CD: Drag Coefficient
* CM: Pitching Moment Coefficient
* CY: Sideforce Coefficient
* Cl: Rolling Moment Coefficient
* CN: Yawing Moment Coefficient

## Stability Derivatives
### Longitudinal Derivatives:
* Zw: How Z-force changes with vertical speed
* Xw: How X-force changes with vertical speed
* Mw: How pitching moment changes with vertical speed
* Zu: How Z-force changes with forward speed
* Xu: How X-force changes with forward speed
* Mu: How pitching moment changes with forward speed
* Zq: How Z-force changes with pitch rate
* Xq: How X-force changes with pitch rate
* Mq: How pitching moment changes with pitch rate
* Zδe: How Z-force changes with elevator deflection
* Xδe: How X-force changes with elevator deflection
* Mδe: How pitching moment changes with elevator deflection

### Lateral Derivatives:
* Yβ: How sideforce changes with sideslip
* Lβ: How rolling moment changes with sideslip
* Nβ: How yawing moment changes with sideslip
* Yp: How sideforce changes with roll rate
* Lp: How rolling moment changes with roll rate
* Np: How yawing moment changes with roll rate
* Yr: How sideforce changes with yaw rate
* Lr: How rolling moment changes with yaw rate
* Nr: How yawing moment changes with yaw rate