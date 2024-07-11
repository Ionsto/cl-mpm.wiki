# Basics
There exist two logical boundary conditions, either boundary conditions that may be locally resolved, or those that may require "global" infomation.

A fixed velocity (Dirichlet) boundary condition that is mesh conforming can be easily implemented with a fixed-bc applied on a single node.
```common-lisp
(make-bc-fixed (list 0 0 0) '(0 0 nil))
```
This creates a ```bc-fixed``` that applies fixed velocity and zero acceleration on x and y, with a roller boundary in the z dimension.
