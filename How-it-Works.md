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

<a href="img/murat_flow.png">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/murat_flow.png]] </a>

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

<a href="img/Murat_sacData">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/Murat_sacData.png]] </a>

The files must have populated headers. Your SAC headers get tested anyway and the result is shown in an excel file named `Header.xls`.

<a href="img/DataHeader">[[https://github.com/LucaDeSiena/MuRAT/blob/master/img/DataHeader.png]] </a>

However, the folder `Utilities_Matlab` contains the function `Murat_testAll`. Use it with the path of the data folder to obtain `Header.xls` and check that the following fields are correct:
***a)*** The P-wave picking in the reference time of the waveform (in seconds);
***b)*** The coordinates of the event in degrees - beware, *the earthquake depth must be in kilometers*;
***c)*** The coordinates of the station - beware, *the station elevation must be in meters*;
***d)*** The origin time of the event (optional) in seconds.

You can use the utility `Murat_changeHdr.m`, located in the `Utilities_Matlab`, to change the header of single files.
<a name="flow3" />

### 3. Look at testing results

After you run the code, look at the folder `Results/Tests`. Inside, you will find several figures that allow you to test how good your data and inversion are. Go to the page [Testing](https://github.com/LucaDeSiena/MuRAT/blob/master/img/murat_flow.png) to undertsand how to read these figures.

<a name="flow4" />

### 4. Look at results

After you run the code, look at the oher folder created by the Testing.Go to the page [Results](https://github.com/LucaDeSiena/MuRAT/blob/master/img/murat_flow.png) to undertsand how to read these figures and files.
