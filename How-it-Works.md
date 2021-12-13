## Contents

1. <a href="#Flow">Flow Chart</a>
1. <a href="#SequenceDiagram">Sequence Diagram</a>
1. <a href="#CircuitBreaker">Circuit Breaker</a>
1. <a href="#Isolation">Isolation</a>
1. <a href="#Threads">Threads & Thread Pools</a>
1. <a href="#RequestCollapsing">Request Collapsing</a>
1. <a href="#RequestCaching">Request Caching</a>

<a name='Flow'/>

## Flow Chart

The following diagram shows a possible workflow to obtain attenuation maps with MuRAT:

<a href="img/murat_flow.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/murat_flow.png]]
_(Click for larger view)_ </a>

The following sections will explain this flow in greater detail:

1. <a href="#flow1">Download `MuRAT` and read the `readme.txt`</a>
1. <a href="#flow2">Prepare data</a>
1. <a href="#flow3">Look at testing results</a>
1. <a href="#flow4">Look at the results</a>

<a name="flow1" />

### 1. Download `MuRAT` and read the `readme.txt`

The first step is to download `MuRAT` from `GitHub` at <https://github.com/LucaDeSiena/MuRAT>. If you are forking the code using GitHub Desktop, remember not to work in the GitHub folder: this must always give you the original code. MuRAT is constantly updated and you likely want to fetch solved bugs and new features upsteam. Create a test folder and start looking at the `readm.txt`e file. The file details all the steps necessary to build the input file. However, this wiki contains a [Create Input Page](https://github.com/LucaDeSiena/MuRAT/blob/master/img/murat_flow.png) dedicated to building your own input file for a given dataset.

<a name="flow2" />

### 2. Prepare data

The second step is to prepare your data. MuRAT works with [SAC files](https://ds.iris.edu/files/sac-manual/) that must be stored into a single folder and corrected for the instrument function:

[/img/Murat_sacData.png]

The files must have populated headers. Your SAC headers get tested anyway and the result is shown in an excel file named `Header.xls`.

[/img/DataHeader.png]

The code takes from the header the following fields:
***a)*** The P-wave picking in the reference time of the waveform;
***b)*** The coordinates of the event;
***c)*** The coordinates of the station;
***d)*** The origin time of the event (optional).

You can use the utility `Murat_changeHdr.m`, located in the `Utilities_Matlab`, to change the header of single files.
<a name="flow3" />

### 3. Look at testing results

<a name="flow4" />

### 4. Look at testing results
