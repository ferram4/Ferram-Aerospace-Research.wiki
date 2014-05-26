FAR uses a trapezoidal approximation for aerofoil shapes.

It assumes the shape being described has exactly 4 sides:
* a leading edge
* a trailing edge
* a wing root
* a wing tip

Furthermore, it assumes both the wing tip and the wing root are parallel to each other and the z axis.

Its relatively easy, with a little eyeballing and measuring, to manually fit a simple trapezoid to a wing mesh.

From this simpler shape, with a little more measuring and trigonometry, a good approximation of a wing's shape can be derived. The exact tools for this depend on the 3D software used, but it would be wonderful if a blender user could create a step-by-step tutorial.

For example, using the Squad SweptWing, we can create this very quick & rough setup:

![Fitting](https://dl.dropboxusercontent.com/u/42665548/KSP/Mods/Info/FAR%20Values/Fitting.jpg)
* Black: Original Squad mesh
* Orange: Created square used for measurements.

![Swept Wing approximation](https://dl.dropboxusercontent.com/u/42665548/KSP/Mods/Info/FAR%20Values/Approximation.jpg)

As one can see, the wing tip, leading and trailing edges are complex shapes in the original mesh, and one must adjust the simpler shape used for measurements to ensure both surface area, angles and lengths are appropriate approximations.

There are no formulas or exact procedures for this, eyeballing and judgement calls will be necessary in case of complex aerofoil.

Some notes:

* FAR assumes the wing starts at the model origin. Therefore, any parts of the mesh over the y axis should be ignored.
* When producing values for controllable surfaces, one should also measure out the ratio of the surface areas of the entire wing and the moving part, and enter that as `CtrlSurfFrac`. In a pinch one can use the value the stock module uses, but these tend to be very rough approximations due the inherent imprecision of the stock model.