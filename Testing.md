## Contents

1. <a href="#TestTypes">Test Files</a>
1. <a href="#Analyses">Video</a>
1. <a href="#Curves">Analyses</a>
1. <a href="#Curves">Curves</a>
1. <a href="#Synthetic">Synthetic Testing</a>

<a name='Videos'/>

### Videos

<a name='TestTypes'/>

## Test Types

MuRAT provides test figures for attenuation, scattering and absorption tomography. These are all in the *Tests* folder. These tests are divided into three categories.

<a name='Analyses'/>

### Analyses

The *Analyses* figures allow for assessing the data quality and inversion (except for the peak delay, which is only regionalised), which changes depending on frequency.

1. For peak delay, the user needs to test the linear increase of peak-delays vs ray length/travel time.

<a href="img/PD_analysis_MSH.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/PD_analysis_MSH.png]] </a>

1. Coda attenuation must be constant with increasing ray length/travel time.

<a href="img/Qc_analysis_6_Hz.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/Qc_analysis_6_Hz.png]] </a>

1. Q-imaging requires the use of normilised direct waves whose log-amplitude decay linearly with ray length/travel time - the output figure allows comparing with the un-normalized amplitude.

<a href="img/CN_analysis_MSH.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/CN_analysis_MSH.png]] </a>

<a name='Curves'/>

### Curves

The *Curves* figures allow for assessing the correct damping for the inversion - you can pick a damping that minimises norm (left) or one that minimises its second derivative (right).

<a href="img/L-curve_Qc_3_Hz.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/L-curve_Qc_3_Hz.png]] </a>

<a name='Synthetic'/>

### Synthetic tests

The *Checkerboard* and *Spike* figures show input and output of the synthetic tests for different frequencies.

<a href="img/Q-Checkerboard_18_Hz_H.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/Q-Checkerboard_18_Hz_H.png]] </a>
