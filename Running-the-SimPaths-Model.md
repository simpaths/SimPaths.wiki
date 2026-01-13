<details>
  <summary><b>1 Prerequisites</b></summary>
 
1. Follow the [guide on forking the repository](https://github.com/centreformicrosimulation/SimPaths#forking-the-repository) and the [guide on setting up the development environment](https://github.com/centreformicrosimulation/SimPaths#setting-up-your-development-environment).
2. [Request access to the data](https://github.com/centreformicrosimulation/SimPaths#access-to-data).

</details>

<details>
  <summary><b>2 Running SimPaths for the first time</b></summary>

1. Locate the [SimPathsStart.java class](https://github.com/centreformicrosimulation/SimPaths/blob/main/src/main/java/simpaths/experiment/SimPathsStart.java). A detailed description the functionality it provides is available [here](https://github.com/centreformicrosimulation/SimPaths/wiki/SimPathsStart).
2. Compile and run the SimPathsStart class.
3. In the pop-up menu, select option number 4 and click "Next."

   ![image](https://github.com/centreformicrosimulation/SimPaths/assets/56582427/c9042177-3fa1-472c-bfe5-b699449810d4)

4. Allow a few minutes for the database to be built.
5. You should now see the GUI.

   ![image](https://github.com/centreformicrosimulation/SimPaths/assets/56582427/0ef65dad-5969-4b5e-9ada-bbb968dd380b)

6. Click the "Build simulation model" button, and when the process finishes, click the "Start simulation" button.
7. You have now successfully run the simulation. Analyse real-time output and modify model parameters if desired.


</details>

<details>
  <summary><b>3 Compiling and running SimPaths with Maven in the command line</b></summary>

SimPaths can also be compiled by Maven ([installation instructions here](https://maven.apache.org/install.html)) and run from the command line without an IDE. After cloning the repository and setting up the JDK, in the root directory you can run:
```
$ mvn clean package
```
... to create two runnable jars for single- and multi-run SimPaths:
```
.
SimPaths/
      ...
      |-- multirun.jar
      |-- singlerun.jar
      `-- src
```

To run a single SimPaths run (with GUI) and set up a population for subsequent multiruns:
```
$ java -jar singlerun.jar
```

</details>

<details>
  <summary><b>4 Running SimPathsMultiRun with parameters</b></summary>

After running SimPathsStart (either with `singlerun.jar` or [SimPathsStart as above](#running-simpaths-for-the-first-time)) to build the experiment, you can run multiple runs with `multirun.jar` using the following options:

- `-r` random seed for first run (incremented by +1 for subsequent runs)
- `-p` simulated population size
- `-n` number of runs
- `-s` start year of runs
- `-e` end year of runs
- `-g` [true/false] show/hide gui
- `-f` write console output to file (in 'output/logs/run_[seed].txt')

e.g.
```
$ java -jar multirun.jar -r 100 -p 50000 -n 20 -s 2017 -e 2020 -g false -f
```

</details>
