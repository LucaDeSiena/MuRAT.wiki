## Contents

1. <a href="#Input">Input</a>
1. <a href="#Analyses">Analyses</a>
  1. <a href="#Peak-Delays">Peak Delays</a>
  1. <a href="#Coda">Coda Attenuation</a>
  1. <a href="#Direct">Body-wave Attenuation</a>
  1. <a href="#Damping">Damping</a>

<a name='Input'/>

## Input
Building the input file requires an understanding of the theory underlying the three techniques. In <a href="https://github.com/LucaDeSiena/MuRAT/blob/master/Documentation_MuRAT.pdf">the Official Documentation</a>, chapters 2-4 are dedicated just to this theory. A detailed description of each input is inside each of the provided input files. A shorter description can be found in this wiki at <a href="https://github.com/LucaDeSiena/MuRAT/wiki/Input-Files">the Input File page</a>.

<a name='Analyses'/>

## Analyses

After running, MuRAT produces a `Tests` folder. Inside, you will find several figures (files **_analysis\_f\_Hz**). They allow assessing the quality of the data and inversion (except for the peak delay, which is only regionalised).

<a name='Peak-Delays'/>

### Peak delays
The hypotheses behind peak-delay imaging is that peaks increase vs travel times. The figure **PD\_analysis\_frequency** allows you to compare the differences (and problems) coming from peak-delay analysis. The user needs to check the fit of the peak-delay behaviour to a line in order to apply the regionalization procedure.

<a name='Coda'/>

### Coda attenuation

Coda attenuation must be constant with increasing ray length to interpret values of Qc as absorption. MuRAT outputs this simple variation for a first-order check on the data. A constant Qc does not mean that the field is diffusive, but indicates that equipartition is likely taking place.

MuRAT4 inverts either with a non-negative Tikhonov solver (`'Tikhonov'`, FISTA, with L-curves and Picard plots from <a href="http://www2.compute.dtu.dk/~pcha/Regutools/">regtools</a>) or with MATLAB's Optimization and Global Optimization Toolboxes (`'Particle'` for particle swarm, `'Annealing'` for simulated annealing, `'Global'` for the genetic algorithm). The Picard condition gives a first glance at how many coda-attenuation parameters will be solved by the inversion in space.

<a name='Direct'/>

### Body-wave attenuation

The coda-normalisation method requires the use of direct waves that decay linearly with travel time (hypocentral distance). The coda-normalisation analysis figure shows how its normalised logarithm decays for increasing travel time (upper panel). The data (black circles), corrected for the coda constant of each ray, are compared to the line given by the average attenuation measured on the data (red line). The lower panel shows the direct energy against travel time on logarithmic axes, without normalisation.

<a name='Damping'/>

### Damping
The inversion for Qc and Q requires damping and/or smoothing parameters for each frequency. Since MuRAT 4.1, damping is relative to the largest singular value ‖A‖ of the inversion matrix: the penalty is (damping·‖A‖)²·‖m‖², so 1 weighs model norm and data misfit equally and the same value acts alike for Qc and Q. Values between 0.01 and 1 are a sensible range; empty means 0.1. MuRAT prints ‖A‖ and the absolute weights for each inversion. Values from older input files are not interchangeable: divide an old absolute value by the printed ‖A‖.

With `'Tikhonov'`, the smoothing value is the weight of a first-difference (gradient) regulariser, also relative to ‖A‖; with the other methods it is the correlation length of the model covariance. The **L-curve** figures (`Tests/LCurve/`, Tikhonov only) show residual against solution norm for damping only, not for smoothing. The global optimisation methods visualise a cost function through the iterations. To compare damping values directly, use `Murat.input.dampingSweepValues`.
