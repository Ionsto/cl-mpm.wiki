# Basics
There exist general types of boundary conditions, either conforming boundary conditions that may be nodally resolved, or those that are applied globally (generally non-conforming).
A fixed (Dirichlet) boundary condition that is mesh conforming can be easily implemented with a fixed-bc applied on a single node.
```common-lisp
(make-bc-fixed (list 0 0 0) '(0 0 nil))
```
This creates a ```bc-fixed``` that applies a fixed (0) displacement, velocity, and zero acceleration on x and y, with a roller boundary in the z dimension.

The most common way of setting boundary conditions is along the edges of the whole domain, which is done with the helper function ```setup-bcs```,
```common-lisp
(cl-mpm/setup:setup-bcs
    sim
    :bottom (list 0 0 nil))
```
here we set the bottom boundary condition of the object ```sim``` to fixed in x and y, and apply no bc on the z direction (by default this is fixed for a 2d model).
The function can take any of the keyword arguments (:left :right :top :bottom :front :back) and will generate the correct bcs automatically.


## Other boundary conditions
The MPM struggles with applying non-conforming boundary conditions, and may require a more global approach to enforcing them.
A couple of types of non-conforming boundary condition are implemented:
 - Frictional contact (penalty formulation)
 - Pressure field (virtual stress method)
 - Buoyancy condition (virtual stress method)

All of these boundary conditions are "force bcs", and are only enforced once per step.
To create a constant pressure condition over the whole domain we can add a bc-pressure object to the simulation's force-bc list,
```common-lisp
(cl-mpm:add-bcs-force-list
sim
(cl-mpm/buoyancy::make-bc-pressure
sim
-10d3
-10d3))
```
here we apply a pressure of -10kPa in both x and y directions.
