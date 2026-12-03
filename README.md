# Visit probability and accessibility within space-time prisms

Code and data for the paper:

> Lyu, J., Liao, F., & Rasouli, S. (2025). Visit probability and accessibility within space-time prism of activity program. *International Journal of Geographical Information Science*, 39(5), 1076–1099. https://doi.org/10.1080/13658816.2024.2378066

## Where to find the code and data

The full replication package is archived on Figshare:

https://doi.org/10.6084/m9.figshare.25257154

It contains the C++ project, the Python scripts, the datasets and an explanatory file with the complete file lists and step-by-step instructions. This repository gives an overview of the package.

## What the code does

Conventional prism-based accessibility measures treat every reachable location as equally accessible. This work simulates how likely each link within the space-time prism (STP) of an activity program (AP) is to be visited, and uses these visit probabilities to define a new accessibility measure (AVP).

The package has two parts.

### 1. C++: visit probability simulation and accessibility measures

Written in C++ and tested in Visual Studio 2019. The code is organized in three modules with separate entry points, designed to be run in sequence.

| Module | Purpose | Switch in `MainFunctions.cpp` |
| --- | --- | --- |
| 1 | Generates the STP for an AP of multiple activities with flexible sequences on a multi-state supernetwork (single mode: car), and simulates the visit probabilities of travel links and activity links at different time points and activity states | `CalculateVisitProbabilityNeeded` |
| 2 | Calculates the proposed accessibility measure (AVP) for activity links of flexible activity locations within the STP | `CalculateAccessibilityMeasuresNeeded` |
| 3 | Calculates three traditional accessibility measures (NAL, AFT, MFT) for comparison with AVP | `CalculateAMAFTNALMFTNeeded` |

Module 1 must be run first. Module 2 reads the output files of Module 1, and Module 3 reads the output files of Module 2. Each module is switched on or off by setting its `bool` variable to `true` or `false`.

The main groups of source files are:

- Multi-state supernetwork construction: `GPSElements`, `ATPInOut`, `ReadWrite`, `ConstructPVNet`, `ConstructSNK`, `GraphElements`, `Graph`, `ConstructPVNSNK`
- Path searching: `PathAndLabels`, `ToolsTBS`
- STP construction and visit probability simulation: `STPVPElements`, `STPVPFuncs_Queue`, `SimulateVisitProbability_Queue`, `MainVisitProbability`
- Accessibility measures: `AccessibilityMeasure`, `MainAccessibilityMeasures`
- File input and output: `ReadWriteFile`

### 2. Python: estimation of holding time density functions

Written in Python 3.10 and tested in PyCharm 2022.3.2. Latent class models for the holding time density functions are estimated by maximum likelihood using the expectation–maximization (EM) algorithm.

| Script | Purpose |
| --- | --- |
| `exponLatentClass_EM.py` | Estimates the exponential latent class model (distribution parameters per class and membership function coefficients) and the associated statistical measures |
| `lognormalLatentClassMLE_EM.py` | Estimates the lognormal latent class model and the associated statistical measures |

The number of latent classes is set with `num_classes` in each script. The estimates and statistics are printed to the console.

## Package structure

```text
cppCodes/
  VisitProbability_STP_AP/
    VisitProbability_STP_AP/      C++ project folder (.vcxproj, .h, .cpp)
    VisitProbability_STP_AP.sln
  DataFiles/                      input data and (empty) output folders

pythonCodes/
  MLE_EM/                         Python project folder
    DataFiles/                    input data (.xlsx)
    exponLatentClass_EM.py
    lognormalLatentClassMLE_EM.py
```

## Data

- **Transport network.** Nodes and links of the road network of North Brabant, the Netherlands, processed from OpenStreetMap shapefiles.
- **Activity programs.** Data on activity programs and flexible activity locations derived from daily mobility GPS trajectories, with socio-demographic characteristics coded as dummy variables in three age groups.
- **Estimated parameters.** Distribution and membership function parameters of the latent class models for travel links and for flexible and fixed activity links.
- **Estimation datasets.** Extra travel time and extra shopping and working durations used to estimate the holding time density functions.

The complete list of data files, with a description of each, is given in Tables 1 and 3 of the explanatory file in the Figshare record.

## How to run

1. Download the package from Figshare and keep the folder structure unchanged, because the code reads and writes files by relative path.
2. C++: open `VisitProbability_STP_AP.sln` in Visual Studio, set the switch of the module you want to run in `MainFunctions.cpp`, and start the program (F5). Run the modules in order.
3. Python: open the `MLE_EM` project, set `num_classes`, and run the script.

Detailed steps and the names of all output files are given in the explanatory file.

## Citation

If you use this code or data, please cite the paper above.
