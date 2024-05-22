# Material point Method (MPM)

The material point method is effectively a finite-element scheme where the integration (material points) points may move independent of the mesh.
It is a Lagrangian method - however it appears to act like an Eulerian scheme in that the grid often stays fixed.

The key idea is that the Material Points (MP) hold all of the infomation about the body(ies) in the system, and that the grid/mesh is used to solve the governing equations.

As such multiple rounds of mapping data to the grid (P2G particle-to-grid) and back (G2P grid-to-particle) is needed.

For an explicit scheme this may be implemented as:
* Reset grid
* Map momentum & mass to grid (P2G)
* Calculate grid velocities & Apply boundary conditions
* Update stress (USF)
* Map forces to grid
* Solve for acceleration F = MA, and update velocity v += dT * F/M
* Map velocity & acceleration back to particles (G2P)
* Update particle velocity & location 