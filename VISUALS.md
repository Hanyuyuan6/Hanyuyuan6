# How the visuals were made

[Back to profile](https://github.com/Hanyuyuan6)

**Brain.** A Monte Carlo simulation with [MCX](https://mcx.space) of one billion photons entering the left side of the head of the Colin 27 atlas, with the tissue properties of the [MCX Colin27 example](https://github.com/fangq/mcx/blob/master/pmcx/examples/demo_colin27_atlas.py). Gold is the light that reaches the cortex during the first 2.1 ns, on a logarithmic scale normalized at each instant; the clock stops there while the picture fades back to the start.

**STSF-TPLS.** Foreground mIoU on MNIST as the measurement SNR falls from 40 to 10 dB: the values of Fig. 2(b) in [arXiv:2607.22077v3](https://arxiv.org/abs/2607.22077v3), interpolated between the four measured points. Gold is direct inference from the measurements; purple reconstructs an image first.

**remote-gpu-trainer.** A schematic of one campaign: rehearse, run in parallel, keep the results, power off.

**SHSI.** A 40×40 bar target measured with the random block Hadamard patterns of the [repository](https://github.com/Hanyuyuan6/SHSI) at 20 dB SNR. One pattern in 32 is shown.

**LDGI.** A 48×48 ring recovered by the loop differential algorithm of the [repository](https://github.com/Hanyuyuan6/LDGI) from 60,000 simulated line patterns.

All scenes are rendered in Blender. Readers who ask their system for reduced motion see still images.

The Colin 27 Average Brain (2008) is used under this notice:

> Copyright (C) 1993–2009 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute, McGill University. Permission to use, copy, modify, and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appear in all copies. The authors and McGill University make no representations about the suitability of this software for any purpose. It is provided "as is" without express or implied warranty.

Holmes CJ, Hoge R, Collins L, Woods R, Toga AW, Evans AC. [Enhancement of MR images using registration for signal averaging](https://dx.doi.org/10.1097/00004728-199803000-00032). *J Comput Assist Tomogr* 22(2), 324–333 (1998). Fang Q, Boas DA. [Monte Carlo simulation of photon migration in 3D turbid media accelerated by graphics processing units](https://doi.org/10.1364/OE.17.020178). *Opt. Express* 17, 20178–20190 (2009).
