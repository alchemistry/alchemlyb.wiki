[alchemical-analysis](https://github.com/MobleyLab/alchemical-analysis) announced in late 2017 that its [features will be moved to alchemlyb](https://github.com/MobleyLab/alchemical-analysis#use-alchemlyb-instead). This is going to be a long and tedious process but it will have the following advantages
- tested (all code coming into alchemlyb is [tested to > 90% coverage](https://github.com/alchemistry/alchemlyb/wiki/Developer-Guide#development), with 95% as a goal)
- modular (functionality as library functions)
- Python 3 (and Python 2)

## User input
The alchemlyb team welcomes user input: please raise an issue in the [Issue Tracker](https://github.com/alchemistry/alchemlyb/issues) for any alchemical-analysis features that you would really like to have in alchemlyb.

Please also feel free to edit this wiki page and contribute to the discussion.

## Desired alchemical-analysis features

Please describe the feature and make a case for why you want it included. Add your name/GitHub handle; feel free to add yourself to any existing entries, too. Popular features are more likely to be migrated.

### More estimators
@orbeckst

- ` -m METHODS, --methods=METHODS`
- missing estimators
  - TI_CUBIC [#21](https://github.com/alchemistry/alchemlyb/issues/21)
  - DEXP [#22](https://github.com/alchemistry/alchemlyb/issues/22)
  - IEXP [#23](https://github.com/alchemistry/alchemlyb/issues/23)
  - GINS [#24](https://github.com/alchemistry/alchemlyb/issues/24)
  - GDEL [#25](https://github.com/alchemistry/alchemlyb/issues/25)
  - UBAR [#26](https://github.com/alchemistry/alchemlyb/issues/26)
  - RBAR [#27](https://github.com/alchemistry/alchemlyb/issues/27)
  - BAR [#28](https://github.com/alchemistry/alchemlyb/issues/28)
- Are some of these estimators more important than others?


### Overlap matrix
@orbeckst

- `-w, --overlap         Print out and plot the overlap matrix.`
- unique functionality, quite useful in visual analysis of the data quality

## Existing features
The following features already exist
- [MBAR and TI estimators](https://alchemlyb.readthedocs.io/en/latest/estimators.html)
- subsampling (with [preprocessing.subsampling.statistical_inefficiency()](https://alchemlyb.readthedocs.io/en/latest/preprocessing/alchemlyb.preprocessing.subsampling.html#alchemlyb.preprocessing.subsampling.statistical_inefficiency) (Does this correspond to the `-n UNCORR, --uncorr=UNCORR` feature??)
- discarding of initial time (`-s EQUILTIME, --skiptime=EQUILTIME`) and more flexible slicing with [preprocessing.subsampling.slicing()](https://alchemlyb.readthedocs.io/en/latest/preprocessing/alchemlyb.preprocessing.subsampling.html#alchemlyb.preprocessing.subsampling.slicing)
- Extract the energy data from the backward direction (`-e, --backward`) can be done with [preprocessing.subsampling.slicing()](https://alchemlyb.readthedocs.io/en/latest/preprocessing/alchemlyb.preprocessing.subsampling.html#alchemlyb.preprocessing.subsampling.slicing) (... I think ... check!)

## Features in alchemlyb but not in alchemical-analysis
The following features only exist in alchemlyb
- equilibrium detection with [preprocessing.subsampling.equilibrium_detection()](https://alchemlyb.readthedocs.io/en/latest/preprocessing/alchemlyb.preprocessing.subsampling.html#alchemlyb.preprocessing.subsampling.equilibrium_detection)
