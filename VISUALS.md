# How the visuals were made

[Back to profile](https://github.com/Hanyuyuan6)

**Banner.** A Monte Carlo simulation with [MCX](https://mcx.space) of one billion photons entering the left side of the head of the Colin 27 atlas, with the tissue properties of the [MCX Colin27 example](https://github.com/fangq/mcx/blob/master/pmcx/examples/demo_colin27_atlas.py). Gold is the light that reaches the cortex during the first 2.1 ns, on a logarithmic scale normalized at each instant; the clock stops there while the picture fades back to the start. Rendered in Blender Cycles.

**Project cards.** One animation, shared by the four cards. Fifty-five beads gather into a Mackay icosahedron, turn, and drift apart again. Fifty-five is one of the magic numbers at which free xenon clusters are especially stable ([Echt, Sattler and Recknagel, 1981](https://doi.org/10.1103/PhysRevLett.47.1121)). A damped spring draws each bead to its place, and beads that touch push each other apart. Ray-traced in Blender Cycles.

Readers who ask their system for reduced motion see still images.

The Colin 27 Average Brain (2008) is used under this notice:

> Copyright (C) 1993–2009 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute, McGill University. Permission to use, copy, modify, and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appear in all copies. The authors and McGill University make no representations about the suitability of this software for any purpose. It is provided "as is" without express or implied warranty.

Holmes CJ, Hoge R, Collins L, Woods R, Toga AW, Evans AC. [Enhancement of MR images using registration for signal averaging](https://dx.doi.org/10.1097/00004728-199803000-00032). *J Comput Assist Tomogr* 22(2), 324–333 (1998). Fang Q, Boas DA. [Monte Carlo simulation of photon migration in 3D turbid media accelerated by graphics processing units](https://doi.org/10.1364/OE.17.020178). *Opt. Express* 17, 20178–20190 (2009).
