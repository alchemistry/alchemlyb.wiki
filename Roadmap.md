# Roadmap for Alchemlyb

## Aims

(Open for discussion!)

1. To provide a modular, robust, and rigorously tested library for alchemical free energy calculations.
2. To provide state-of-the-art and best-practice implementations of algorithms for (1) pre-processing and (2) estimation
3. To provide modular tools for the analysis of sampling and convergence of alchemical free energy calculations.
4. To make it easy to couple structural analysis (e.g. conformations, dihedrals, other abitrary coordinate-based features, solvation, ligand degrees of freedom) with alchemical analysis. alchemlyb already makes it easy to pre-process  "alchemical" dataframes (dH/dl or u_nk timeseries) by slicing but this needs to be shown-off (examples, tutorial).
5. To become a sustainable, community-driven project.


## Interested parties
- Oliver Beckstein [@orbeckst](https://github.com/orbeckst), Arizona State University
  - currently maintaining the library (in stewardship mode...)
  - uses it in-house
- Michael Shirts, University of Colorado Boulder
  - Working to get the nice features of [alchemical-analysis](https://github.com/MobleyLab/alchemical-analysis) on top of an extensible library. 
- Bryce Allen, STX, [@brycestx](https://github.com/brycestx)
  - Somewhat limited bandwidth but working with [@shuail](https://github.com/shuail) and [@marcelschumann2](https://github.com/marcelschumann2) to contribute amber parsers and tests.
- David Mobley, UCI [@davidlmobley](https://github.com/davidlmobley)
  - Limited bandwidth at present, but ultimately someone from the group will likely be involved, plus I can pass on lessons learned, things to avoid, etc. 
  - Very involved with legacy alchemical analysis, but also currently afraid of changing anything in it because of the lack of continuous integration testing to ensure that changes don't break it (bad) or make it incorrect (worse).

## Immediate/pressing requirements
### parsers
- Amber TI [#10](https://github.com/alchemistry/alchemlyb/issues/10)
- Gromacs extended ensemble [#14](https://github.com/alchemistry/alchemlyb/issues/14): 
  - lambda exchange

(Note that each should be accompanied by tests; Ideally, tests should be written first to allow for test-driven development.)

### test data
We need small data sets for *test driven* development. Data sets are packaged separately in the [alchemistry/alchemtest](https://github.com/alchemistry/alchemtest) package. See [contributing data to alchemtest](https://github.com/alchemistry/alchemtest/wiki/contributing) for further details.

**Data needed**:
- Amber TI [#10](https://github.com/alchemistry/alchemlyb/issues/10)
- Gromacs extended ensemble [#14](https://github.com/alchemistry/alchemlyb/issues/14)


## Longer-term requirements
- Data for Chodera's Yank; coordinate with Chodera lab?
