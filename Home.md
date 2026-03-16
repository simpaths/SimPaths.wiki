# SimPaths Wiki

Welcome to the Wiki of the [SimPaths](https://github.com/centreformicrosimulation/SimPaths) project! For the web based version click [here](https://centreformicrosimulation.github.io/SimPaths/)


This Wiki serves as the central hub for all documentation related to our project. Whether you are a new contributor, user, or just curious about what we are working on, you'll find useful information here.

SimPaths is an open-source framework for modelling individual and household life course events across multiple domains. The framework projects life histories over time, developing detailed representations of career paths, family and intergenerational relationships, health, and financial circumstances. As a family of models, SimPaths offers a dynamic simulation of how life events evolve and interact within populations. For a detailed description of the building blocks of the model, visit the [Model structure](https://github.com/centreformicrosimulation/SimPaths/wiki/1.-Model-structure) page.  

SimPaths builds upon `JAS-mine`, an open-source Java platform designed for discrete-event simulations. Useful resources on `JAS-mine` are collected in the [Centre for Microsimulation and Policy Analysis website](https://www.microsimulation.ac.uk/jas-mine/resources/).
 
SimPaths models currently exist for the UK, Greece, Hungary, Italy, and Poland. This page refers to the UK model; the other European models are available at the corresponding [SimPathsEU](https://github.com/centreformicrosimulation/SimPathsEU) page.

Research based on SimPaths is rich and growing. See the full list of published and working papers in the [Research](https://github.com/centreformicrosimulation/SimPaths/wiki/0.-HOW-TO-CITE-&-RESEARCH) page.

***
# Outline 


# [0. How to cite & Research](https://github.com/centreformicrosimulation/SimPaths/wiki/0.-HOW-TO-CITE-&-RESEARCH)
A list of references for SimPaths, including the SimPaths reference paper that users are requested to cite in their derived work.

# [1. Model structure](https://github.com/centreformicrosimulation/SimPaths/wiki/1.-MODEL-STRUCTURE)
All the basic information on SimPaths and the functionality provided by the model.

# [2. Input data](https://github.com/centreformicrosimulation/SimPaths/wiki/2.-INPUT-DATA)
SimPaths runs with demo data. This section explains how to apply for input data representative of the UK population.

# [3. End-Users guide](https://github.com/centreformicrosimulation/SimPaths/wiki/3.-END%E2%80%90USERS-GUIDE)
How to run the model though the GUI, modify parameters, create scenarios, and perform uncertainty analysis.

# [4. Developers guide](https://github.com/centreformicrosimulation/SimPaths/wiki/4.-DEVELOPERS-GUIDE)
How the code is structured and how to modify it.

# [5. Model validation](https://github.com/centreformicrosimulation/SimPaths/wiki/5.-Model-validation)
How to validate simulated outputs against real survey data.

# [6. Focus](https://github.com/centreformicrosimulation/SimPaths/wiki/6.-FOCUS)
 How to make the best use of the embedded JAS-mine functionalities. 

# [7. Video tutorials](https://github.com/centreformicrosimulation/SimPaths/wiki/7.-VIDEO-TUTORIALS)
Step-by-step instructions from installing the environment to understanding the code structure and running SimPaths simulations.

# Repository Structure

```
SimPaths/
├── config/                              # YAML configuration files for simulation runs
│   ├── default.yml                      # Default simulation parameters (fully annotated)
│   ├── test_create_database.yml         # Database creation config (CI)
│   └── test_run.yml                     # Test run config (CI)
│
├── documentation/                       # Quick-reference docs (this folder)
│   ├── wiki/                            # Website source (model description, guides, research)
│   ├── SimPaths_Variable_Codebook.xlsx  # Variable definitions for output CSVs
│   ├── SimPaths Stata Parameters.xlsx   # Parameter comparison: Stata do-files vs Java
│   └── SimPathsUK_Schedule.xlsx         # Event schedule with corresponding Java classes
│
├── input/                               # Input data and parameters
│   ├── InitialPopulations/
│   │   ├── training/                    # De-identified training population (included in repo)
│   │   └── compile/                     # Stata pipeline: builds populations, estimates regressions
│   │       ├── do_emphist/              # Employment history reconstruction sub-pipeline
│   │       └── RegressionEstimates/     # Regression coefficient estimation scripts
│   ├── EUROMODoutput/
│   │   └── training/                    # Training UKMOD outputs (included in repo)
│   ├── DoFilesTarget/                   # Stata scripts that generate alignment targets
│   ├── reg_*.xlsx                       # Regression coefficient tables
│   ├── align_*.xlsx                     # Alignment targets
│   ├── projections_*.xlsx               # ONS demographic projections
│   ├── scenario_*.xlsx                  # Scenario-specific parameter overrides
│   ├── policy parameters.xlsx           # Tax-benefit policy parameters
│   ├── validation_statistics.xlsx       # Validation targets
│   ├── input.mv.db                      # H2 donor database (generated by setup)
│   ├── EUROMODpolicySchedule.xlsx       # Policy year mapping (generated by setup)
│   └── DatabaseCountryYear.xlsx         # Macro parameters (generated by setup)
│
├── output/                              # Simulation outputs (created at runtime)
│   └── <run-folder>/
│       ├── csv/
│       │   ├── Statistics1.csv          # Income distribution, Gini, S-Index
│       │   ├── Statistics2<N>.csv       # Demographics by age and gender
│       │   ├── Statistics3<N>.csv       # Alignment diagnostics
│       │   ├── Person<N>.csv            # Person-level output
│       │   ├── BenefitUnit<N>.csv       # Benefit-unit-level output
│       │   └── Household<N>.csv         # Household-level output
│       ├── database/                    # Run-specific persistence output
│       └── input/                       # Copied run input artifacts
│
├── src/
│   ├── main/java/simpaths/
│   │   ├── data/                        # Parameters, input parsing, filters, statistics
│   │   ├── experiment/                  # Entry points: SimPathsStart, SimPathsMultiRun,
│   │   │                                #   SimPathsCollector, SimPathsObserver
│   │   └── model/                       # Core simulation: Person, BenefitUnit, Household,
│   │       ├── decisions/               #   intertemporal optimisation grids
│   │       ├── enums/                   #   categorical variable definitions
│   │       ├── taxes/                   #   EUROMOD donor matching
│   │       └── lifetime_incomes/        #   synthetic income trajectory generation
│   └── test/java/simpaths/             # Unit and integration tests
│
├── validation/                          # Stata validation scripts and reference graphs
│   ├── 01_estimate_validation/          # Predicted vs observed for each regression module
│   └── 02_simulated_output_validation/  # Simulated output vs UKHLS survey data
│
├── pom.xml                              # Maven build configuration
├── singlerun.jar                        # Single-run executable
└── multirun.jar                         # Multi-run executable
```

CSV filenames follow the pattern `<EntityClass><RunNumber>.csv`. With a single run the suffix is `1`; with multiple runs each run produces its own numbered file.

For a description of the variables in output CSV files, see `documentation/SimPaths_Variable_Codebook.xlsx`. For a description of each `reg_*`, `align_*`, and `scenario_*` input file, see [Model Parameterisation](../documentation/wiki/overview/parameterisation.md) on the website.

## Setup-generated artifacts

Running setup (`multirun -DBSetup`) creates or refreshes three files in `input/`:

- `input.mv.db` — H2 database of EUROMOD donor tax-benefit outcomes
- `EUROMODpolicySchedule.xlsx` — maps simulation years to EUROMOD policy systems
- `DatabaseCountryYear.xlsx` — year-specific macro parameters

These must exist before any simulation run. If they are missing, re-run setup.

## Training mode

The repository includes de-identified training data under `input/InitialPopulations/training/` and `input/EUROMODoutput/training/`. If no initial-population CSV files are found in the main input location, SimPaths automatically switches to training mode. Training mode supports development and CI but is not intended for research interpretation.

## Logging

With `-f` on `multirun.jar`, logs are written to `output/logs/run_<seed>.txt` (stdout) and `output/logs/run_<seed>.log` (log4j).
