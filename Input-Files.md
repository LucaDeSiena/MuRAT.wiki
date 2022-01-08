## Contents

1. <a href="#InputMLX">Input MLX Files</a>
1. <a href="#Sections">Sections</a>
  1. <a href="#General">General Fields</a>
  1. <a href="#PeakDelay">Peak Delay</a>
  1. <a href="#Direct">Direct-Wave Attenuation</a>
  1. <a href="#Coda">Coda-Wave Attenuation</a>
  1. <a href="#GeometryVelocity">Geometry and Velocity</a>
  1. <a href="#Inversion">Inversion</a>

<a name='InputMLX'/>

## Input MLX Files
The .mlx format in Matlab allows rich commenting and documenting of Matlab commands. After providing SAC data in the correct format, building these input files becomes the most important and time-consuming activity for the user.

<a name='Sections'/>

## Sections

The input files are divided into the following sections:

<a name='General'/>

### General
This sections sets the path of the data directory, defines the name of the folder where results will be stored, and if the user wants to use a parallelized or sequential inversion, and in case with how many cores. ***Murat.input.workers*** must be left empty ([]) for using the sequential code.

<a name='PeakDelays'/>

### Peak delays

<a name='Coda'/>

### Coda attenuation

<a name='Direct'/>

### Body-wave attenuation

<a name='Inversion'/>

### Inversion
