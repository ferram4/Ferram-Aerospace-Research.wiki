# Static Analysis with FAR (Under Construction)
Ferram Aerospace Research (FAR) allows for users to perform static analysis on aircraft in the Space Plane Hanger (SPH). The static analysis  window can be brought up by clicking on the FAR icon in the toolbar in the SPH, then clicking the "Static" button at the top of the FAR Control & Analysis Systems window that pops up.

### Lower and Upper Bounds and Number of Points

### Two Types of Sweeps

### Flap Setting
If flaps are included on the aircraft, they will affect the lift, drag, and pitching moment. FAR will simulate aircraft performance at any flap setting. A flap setting of 0 represents no flaps (fully retracted) and a flap setting of 3 represents full flaps (fully deployed). In general, flaps increase lift and drag coefficients, decrease the pitching moment coefficient.

### Pitch Setting
To simulate the airplane behavior with control surfaces deflected, FAR allows the user to specify a pitch setting. This is the amount that the elevators and other pitch control surfaces are deflected.  A value of 0 represents no deflection, and a value of 1 represents full deflection. Deflecting elevators in general increases the lift and drag coefficients, and either increases or decreases the pitching moment coefficient depending on aircraft configuration (decreases for conventional configurations, increases for canards).

### Fuel Status
When airplanes burn fuel, the center of mass of the aircraft moves. This can greatly impact the stability of the aircraft. Check this box to simulate the aircraft with a full fuel load, and uncheck it to simulate the aircraft with no fuel.

### Spoilers
If spoilers are included on the aircraft, checking this box will tell FAR to simulate the aircraft with spoilers deployed. Spoilers in general decrease the lift coefficient, and increase the drag and pitching moment coefficients.

### Update CoL
Because FAR overrides the stock game's aerodynamics, it also needs to override the code that draws the "Center of Lift" (CoL) indicator, which indicates the Center of Lift, or Neutral Point, of the aircraft. Sometimes, however, the game still draws this indicator as if the stock aerodynamics were in effect. If this happens, users can click the "Update CoL" button to redraw the indicator with FAR aerodynamics.

Written for FAR v0.13.3.