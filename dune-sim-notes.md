Three options for dune sim now:

- `P0`: FVM
- `Pk`: FEM
- `P0Pk`: mixed method, compartments with triangles do FEM, compartments with squares do FVM

Note: currently `P0Pk` ~2x slower due to runtime checking of element type for each evaluation

Note: could now use FVM with square grid to do pixel simulations: more or less direct comparison to built-in explicit solver: nice for testing.

Also: there is a singlecompartment version of dune, which will be faster for the case where there is not diffusion between compartments.

To do flux across membrane:

- still need explicit compartment for the membrane
- can now use `P0Pk`, with a boundary of single squares for the membrane.
   - allows for species to live on membrane
   - allows for optional diffusion within membrane
   - boundary condition is continuity, and concentration is constant within a square
- compared to doing FEM, advantage is can avoid diffusion within the membrane compartment
- disadvantage is forcing concentration to be constant along edge of square on FEM side, where it should instead be varying: this also causes discontinuities between FEM elements, which should not be the case for FEM method, and this increases the stiffness of the problem
- note: squares need the points on the lines of both sides of membrane to match 1to1, i.e. non additional vertices on one side without a corresponding one on the other side. Might need some fiddling to get this to work.
- in future: also simple method with only FEM triangles, specifying flux across membrane as function of concentrations on both sides

- note: FVM requires orthogonal grid, in the case that we want diffusion within the membrane the squares should be as close to square as possible: see mesh quality metrics. Not an issue if we don't want diffusion within the membrane.