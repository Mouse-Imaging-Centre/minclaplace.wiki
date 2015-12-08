While minclaplace will calculate cortical thickness on any properly labelled mouse brain, the default the cortical thickness maps will be generated on a grid of points which are unique to each individual brain. This makes direct comparisons for statistical purposes difficult.

In order to produce useful cortical thickness measures, all subjects must have their cortex measured at the same points to allow 1:1 correspondence.

This entry will describe one possible method to achieve consistent cortical thickness measures across a population for later statistical analysis.

Generally, the steps are:

1. Locate (or generate) an atlas with labels consistent with https://github.com/Mouse-Imaging-Centre/minclaplace/wiki/LaplaceGrid
2. Generate a cortical surface from that atlas using minclapalce
3. Cleanup, smooth and possibly subsample that surface using AMIRA or meshlab
4. Use pydpiper's MAGeT toolchain to generate a consensus label set for each subject
5. Use the MAGeT transforms to generate a consensus cortical surface from the surface generated in 3
6. Generate the grid files using minclaplace for each subject as per https://github.com/Mouse-Imaging-Centre/minclaplace/wiki/LaplaceGrid
7. Calculate cortical thickness at each vertex on the subject-specific surface using minclapalace