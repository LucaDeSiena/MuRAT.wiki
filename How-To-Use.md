## Contents

1. <a href="#Analyses">Analyses</a>
  1. <a href="#Peak-Delays">Peak Delays</a>
  1. <a href="#Coda">Coda Attenuation</a>
  1. <a href="#Direct">Body-wave Attenuation</a>
  1. <a href="#Damping">Damping</a>

<a name='Analyses'/>

## Analyses

After running, MuRAT produces a `Tests` folder. Inside, you will find several figures (files **_analysis\_f\_Hz**). They allow assessing the quality of the data and inversion (except for the peak delay, which is only regionalised).

<a name='Peak-Delays'/>

### Peak delays
The hypotheses behind peak-delay imaging is that peaks increase vs travel times. The igure \ref{Fig: PDAnalysis} **PD\_analysis\_frequency** figuresallow you to compare the differences (and problems) coming from peak-delay analysis. The user needs to check the fit of the peak-delay behaviour to a line in order to apply the regionalization procedure.

<a name='Coda'/>

### Coda attenuation

Coda attenuation must be constant with increasing ray length to interpret values of Qc as absorption. MuRAT outputs this simple variation for a first-order check on the data. A constant Qc does not mean that the field is diffusive, but indicates that equipartition is likely taking place.

We perform the inversion using the external packages <a href="http://www2.compute.dtu.dk/~pcha/Regutools/">regtools</a> and their evolution for iterative regularisation, the <a href="http://people.compute.dtu.dk/pcha/IRtools/">IRTools</a>. The Picard condition gives a first glance at how many coda-attenuation parameters will be solved by the inversion in space.

<a name='Direct'/>

### Body-wave attenuation

The coda-normalisation method requires the use of direct waves that decay linearly with travel time (hypocentral distance). The coda-normalisation analysis figure shows how its normalised logarithm decays for increasing travel time (upper panel). The data (black circles) are compared to the analytical forward with average attenuation measured on the data (red stars). The middle panel shows the behaviour of direct energy Without normalisation and correction for the velocity model. The inversion is tested with the usual Picard condition, showing that, for the chosen parametrisation, more than half of the parameters is solved.

<a name='Damping'/>

### Damping
The inversion for $Q_c$ and $Q$ requires to set damping and/or smoothing parameters for each frequency. The $L\_curve*$ figures show the relation between residual and norm of the solution, if using the \textit{regtools} \citep{hansen07}. Nevertheless, it is more sensible to employ the \textit{IRTools} \citep{gazzola19}, as they offer much better stability for large inversion problems and allow visualising a cost function considering both damping and smoothing \citep{rawlinson16}. In Fig.  \ref{Fig: Lcurve_MSH}, these two plots and corresponding cost functions are shown for the MSH dataset at 6 Hz. The $Q_c$ inversion is way more unstable, as hinted by the Picard condition (Fig. \ref{Fig: QcAnalysis_MSH}), as shown by the difference between minimisation parameters (two orders of magnitude). The red rectangle shows that damping and smoothing are basically the same for the $Q$ inversion, which solves the majority of the model parameters (Fig. \ref{Fig: CNAnalysis_MSH}, Picard condition). However, in both cases a minimum is reached.
