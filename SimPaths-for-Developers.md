# [API Documentation Link](https://centreformicrosimulation.github.io/SimPaths/javadoc/)

The website above is generated using [Maven's Javadoc Plugin](https://maven.apache.org/plugins/maven-javadoc-plugin/).

Javadoc is a Java tool that automatically generates HTML documentation from [Javadoc comments](https://www.oracle.com/uk/technical-resources/articles/java/javadoc-tool.html) embedded in the source code.  

The documentation website is updated automatically whenever a commit is pushed to the `develop` branch of SimPaths. This process is handled via GitHub Actions using a [Javadoc-publisher workflow developed by MathieuSoysal](https://github.com/MathieuSoysal/Javadoc-publisher.yml). The workflow file is available [here](https://github.com/centreformicrosimulation/SimPaths/blob/develop/.github/workflows/publish-javadoc.yml).

To update the API documentation, add or modify Javadoc comments in the source code following [this guide](https://www.oracle.com/uk/technical-resources/articles/java/javadoc-tool.html), then push your changes to the `develop` branch.

## Workflow Details

[The workflow](https://github.com/centreformicrosimulation/SimPaths/blob/develop/.github/workflows/publish-javadoc.yml) automates the generation and publishing of HTML documentation from Javadoc comments whenever changes are pushed to the `develop` branch.

```
on:
  push:
    branches:
      - develop  # Only publish when pushing to develop branch
```

The code is checked out from the `develop` branch, Java 19 is installed, and SimPaths is compiled.


```
jobs:
  publish-javadoc:
    runs-on: ubuntu-latest
    permissions:
      contents: write  # Needed to push to the javadoc branch

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up JDK 19
        uses: actions/setup-java@v3
        with:
          java-version: '19'
          distribution: 'temurin'
          cache: maven

      - name: Build (optional if Javadoc needs compiled sources)
        run: mvn -B compile --file pom.xml
```

The documentation is then generated from the Javadoc comments in the code.


```
- name: Generate Javadoc
        run: mvn javadoc:javadoc --file pom.xml
```

Finally, the generated documentation is deployed to the `javadoc` branch of the SimPaths repository.
 

```
- name: Deploy Javadoc to branch
        uses: MathieuSoysal/Javadoc-publisher.yml@v3.0.2
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          javadoc-branch: javadoc
          java-version: 19
          target-folder: javadoc # Specifies the folder in which the documentation is saved 
          project: maven
```

The published documentation is hosted using [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). GitHub Pages is a service that hosts static websites directly from a GitHub repository.

GitHub pages is combined with the GitHub Actions workflow to ensure that the documentation is always up to date without the need for manual deployment:

- The `javadoc` branch contains the generated HTML API documentation.
- GitHub Pages is configured to use this branch as the site’s content source.
- Each time the GitHub Actions workflow updates the `javadoc` branch, GitHub Pages automatically refreshes the live site.


***


# Modifications to SimPaths: Introducing a New Variable in SimPaths (an Application using "Ethnicity")

This page explains how to add a new variable to the SimPaths model. A similar approach can be used to add other variables. This example concerns the insertion of an additional variable, "Ethnicity", named `dot01`, defined in six categories, and whose issue is detailed [here](https://github.com/centreformicrosimulation/SimPaths/issues/212). Before starting, the user must be sure to have carefully read and be set to Point 2.2 of the page [_SimPaths Development_](https://github.com/centreformicrosimulation/SimPaths/wiki/SimPaths-Development). This tutorial starts from that point.

## Update the input data
Before starting, the user must ensure that they have the updated version of the data for the model, which shall include the variable(s) to be added to the code. If not, they should get the [UKHLS](https://beta.ukdataservice.ac.uk/datacatalogue/studies/study?id=6914) (Understanding Society) and [WAS](https://beta.ukdataservice.ac.uk/datacatalogue/studies/study?id=7215) (Wealth and Assets Survey) data from the [UK Data Service](https://ukdataservice.ac.uk/) (DS) and generate the input data for the model using these datasets and the [do files from GitHub](https://github.com/centreformicrosimulation/SimPaths/tree/main/input/InitialPopulations/compile).

## Load the `dot01` variable in SimPaths

### 1. Define a 6-category Ethnicity enum
In the enums folder, create an [enum class](https://www.microsimulation.ac.uk/jas-mine/resources/key-java-concepts/enums/) for the variable, as illustrated in the image below.
![image](https://www.dropbox.com/scl/fi/80yt50stokc57jgext4hl/Capture-d-cran-2025-07-21-11.47.05.png?rlkey=9boedmt4vezy5k1s2x7t2ue55&st=la9nsni0&raw=1)

### 2. Add the `dot01` variable to the list of individual characteristics
In the Parameters.java file, there are string arrays that define which variables are loaded from the donor populations and the initial populations files. As `dot01` is available only in the initial population files, it has to be added to the person variable initial array (`PERSON_VARIABLES_INITIAL`). See image below.
![image](https://www.dropbox.com/scl/fi/zes4qd1nq4qnk35k8lsrl/Capture-d-cran-2025-07-21-12.14.35.png?rlkey=mlxi0cq5bfm94uxpwgxs0n9dt&st=6pr9ss1c&raw=1)

## Modify the SQL Tables
At this point, the code that generates the SQL tables needs to be modified to make sure that these tables include the new categorical variable `dot01`. To this end, the DataParser.java file in the startingpop folder must be updated. In particular, the new chunk of code has to be added to the `parse()` method (see image below).
![image](https://www.dropbox.com/scl/fi/sqyb6648vd6irbcnydi9o/Capture-d-cran-2025-07-21-14.30.50.png?rlkey=98wkyfkqbrkgrlyimpqyamjh0&st=c60k8v9t&raw=1)
When the method is expanded, in the block `try{}`, there are the SQL commands to insert the various persons' characteristics in the tables. Here, the lines to insert the ethnicity should be added, paying attention to use the same categorical specification given in the Ethnicity enum class (see image below).
![image](https://www.dropbox.com/scl/fi/skct50a3g348jkfowpgix/Capture-d-cran-2025-07-21-15.07.16.png?rlkey=chlxw1vvlx0bod5ppiussfrtw&st=zzctbn8b&raw=1)

## Define the Ethnicity variable in the Person class
The Person class is one of the core parts of the model, as it is the blueprint of individuals in SimPaths. Here, the new variable should be `@Enumerated()`, which is a Java annotation used on enum fields in classes to tell the persistence provider (like _Hibernate_ or _Jakarta_) how to save the enum into a database column. In other words, it allows to map the Java object/instance into the SQL table.
Practically, the code will look like in the image below.
![image](https://www.dropbox.com/scl/fi/pkl98w4frp91t72416o9l/Capture-d-cran-2025-07-21-17.11.29.png?rlkey=wa7k5h19rvwk9zgqighcdvec5&st=8ng1yqg6&raw=1)
Now that the variable has been added to the Person class, it should be provided with a getter/setter. To do so, it is sufficient to right-click on the variable name`dot01`, then "Generate" > "Getter"/"Setter" (see image below).
![image](https://www.dropbox.com/scl/fi/uw70ocxzz2w1v0mw0muoj/Capture-d-cran-2025-07-21-17.45.48.png?rlkey=1hib889nubsen1jl7uc7cdeb7&st=2vaspz49&raw=1)
Once added, the Getter and Setter should look as in the image below, and they should be moved at the end of the file together with those of other variables.
![image](https://www.dropbox.com/scl/fi/nrht32rny0kdjomb108ra/Capture-d-cran-2025-07-21-17.56.25.png?rlkey=wc5otf6vvl2y9n7p0ct1pxxet&st=gn7wdwx4&raw=1)
After the variable is inserted with getters and setters, the [constructors](https://www.digitalocean.com/community/tutorials/constructor-in-java#constructor-overloading-in-java) in the Person class must be updated to include this new variable. For Ethnicity, there are two constructors at play. The first one, `public Person (Person originalPerson, long seed, SampleEntry sampleEntry) {...}`, is the one that is used to clone the person. The second one, `public Person(Gender gender, Person mother) {...}`, is the one for the new born, which takes as argument the gender and the mother and "creates" a child. As ethincity is assumed to be taken after the mother's, it will be sufficient to add a line `dot01 = mother.getDot01();`, where it is stated so (_i.e._, the person's ethnicity - `dot01` - is equal to the person's mother's one `mother.getDot01()`).
<!-- When the initial populations are created, the user can select the number of observations. Hence, the simulation samples households with replacement using sample weights until the desired number is reached. This means that some households can be generated based on the existing ones in the initial survey data. To carry out this process, the model uses constructors, which are coded in the namesake section of the Person class. -->

## Update the Regressors List
The regressions' estimates for education, fertility, health, etc. stored in /SimPaths/input (originally obtained by running the do files in /SimPaths/input/InitialPopulations/compile/RegressionEstimates) indicate what covariates enter each regression. As Ethnicity is now part of the initial populations' variables, it can also be used for one or more of these regressions. Therefore, similarly to all the other covariates, it must be listed in the `public enum DoublesVariables {}` list (in the Section _implements IDoubleSource for use with Regression classes_) in the Person.java file.[1](#footnote-1)
First, the user should make sure that the variable is coded exactly as it is inserted in the regressions. For example, in our case, Ethnicity enters the regressions in the form of four dummy variables (whose the first one is excluded as residual):
`Ethn_White,` (=1 if the individual is White; =0 otherwise)
`Ethn_Asian,` (=1 if the individual is Asian; =0 otherwise)
`Ethn_Black,` (=1 if the individual is Black; =0 otherwise)
`Ethn_Other,` (=1 in all the other cases; =0 otherwise)
Thus, this list should be coded identically under the `public enum DoublesVariables {}` list in the Person class.
Secondly, the user has to "populate" the values of these variables, following the specification defined in the Ethnicity enum created earlier. Below the `public enum DoublesVariables {}` list in the Person class, there is a method defined as follows, where this procedure is carried out for all the variables in the `DoublesVariables {}` list.

    public double getDoubleValue(Enum<?> variableID) {    
        switch ((DoublesVariables) variableID) {...} }

In particular, the functioning of the four binary variables defined above should be elaborated within the `switch` control list, as illustrated below.
![image](https://www.dropbox.com/scl/fi/8dtyshltvfjodhx8931xl/Capture-d-cran-2025-07-23-14.24.29.png?rlkey=nrp5xf0slnvovl09xpy9v9ry3&raw=1)

## Conclusions
After having completed all these steps, the variable will be available in SimPaths. It is the user's responsibility to run the model until the final simulation step to make sure that all the changes have been implemented correctly and that the model functions with the new variable.

<a name="footnote-1">[1]</a> When a regression is run on benefit units (rather than persons), the corresponding list is `public enum Regressors {}` in the BenefitUnit.java file.


***


# SimPaths Development

In this page, the various steps that are necessary to make changes to SimPaths and for them to be correctly implemented in the code and committed via GitHub (_i.e._, made available to other users) are explained.

**Requirements**
- GitHub account
- Java Development Kit (JDK)
- IDE (Integrated Development Environment)

In the following sections, explanatory screenshots are presented from both the GitHub browser and GitHub Desktop. While the latter is not required, GitHub Desktop provides a very user-friendly graphical user interface (GUI). It clearly visualises commits, branches, changes, and merge conflicts, and it is ideal for beginners or those who prefer not to use the command line. Additionally, it is designed for a quick setup and a seamless GitHub account integration. Thus, for the sake of contributing to SimPaths development, GitHub Desktop is a complete tool. However, it is not necessary; the user can entirely operate with the browser version in combination with the IDE or any other Git-integrated tool, _e.g._, GitKraken (GUI) or Git CLI (Command Line).
As an IDE, this guide uses IntelliJ IDEA, which is also our recommendation (especially for beginners). A valuable alternative is Eclipse, whose GUI is less intuitive, but it is fully open-source and highly extensible.
Please ensure that the GitHub account is active and already connected to the chosen IDE (and GitHub Desktop, if the user wishes to use it).

## Branches and Forks in GitHub Repositories
A GitHub repository (repo) is characterised by _branches_ and _forks_. While they are both tools for parallel work and development, they operationally differ.
A branch is a parallel version of the code within the same repository. To integrate changes made in a branch into another, it suffices to merge it back into the original branch via a pull request (PR) or direct merge.
A fork is a copy of an entire repository (including its history) under a different GitHub account. It creates a completely separate project, where changes can be made without affecting the original repo. To integrate these changes into the original repository, a PR is submitted to the repo owners/maintainers. Once the PR is approved, the changes are merged into the target branch of the original repo.

## SimPaths GitHub Repository
SimPaths code is stored in a public [GitHub repo](https://github.com/centreformicrosimulation/SimPaths). The operative branches are `main`, which contains the most stable release, and `develop`, where modifications and updates are implemented. As outlined in the diagram below, to make changes in SimPaths, users are requested to: 1) fork the original repo under their GitHub account; 2) carry out all the modifications on a new branch originated from the `develop` branch of their forked repository; 3) commit and send a pull request to the maintainers.

![image](https://www.dropbox.com/scl/fi/0dhv5z8rbcqfwi58khjgj/scheme.png?rlkey=dk735e2nrcz35pqltsxfkvmgm&raw=1)

These steps are detailed below.


#### 1. Forking SimPaths Repo
1. On the [SimPaths repo homepage](https://github.com/centreformicrosimulation/SimPaths) (see below), click on the top-right button "Fork". When hovering over it, the message _Fork your own copy of centreformicrosimulation/SimPaths_ will automatically appear. ![image](https://www.dropbox.com/scl/fi/ql0ac9lpfc7olpttjidxv/Capture-d-cran-2025-07-16-15.54.25.png?rlkey=mlwykxxixgbxyvkihkoaw191l&st=ientbqmv&raw=1)

2. Once clicked on "Fork", the following page will open. It is recommendable to give a distinguishable name to the repository (_e.g._, "SimPathsFork"). Regardless of the name, please ensure that the box _Copy the_ `main` _branch only_ is unticked (as in the image below). Then, click on the green button "Create fork".
![image](https://www.dropbox.com/scl/fi/4c4ehd48g3g8w8fcbmyc4/Capture-d-cran-2025-07-16-16.22.33.png?rlkey=d4zaiu8176742rgd4a6la3dom&st=7oaa7wsf&raw=1)
After the fork is created, a page identical to the SimPaths repo homepage will open automatically. The only difference is that, instead of the white-and-purple SimPaths logo, there will be the user GitHub account icon/picture, with text below saying _forked from centreformicrosimulation/SimPaths_. This confirms the creation of a copy of the entire SimPaths repo under the user GitHub account.

3. At this point, the user is ready to clone the code by clicking on the green button "<> Code", and then on the icon with the two overlapping squares to the right of the url (see image below). When hovering over it, an automatic message _Copy url to clipboard_ will appear, which will turn automatically in _Copied!_, once clicked.
![image](https://www.dropbox.com/scl/fi/bf06dll0xloi64qzlqadh/Capture-d-cran-2025-07-16-16.51.36.png?rlkey=8fw1zjq3603d51gdk8bnlehd7&st=22e837j7&raw=1)

4. Now that the link is copied, the user is ready to open the cloned repository. This can be done either in the IDE (IntelliJ IDEA, in our case) or on GitHub Desktop. In both cases, expect a few-minute time for the repository to be cloned.
**IntelliJ IDEA**
On the IntelliJ IDEA homepage, there are three buttons at the top-right corner. The user should click on the rightmost "Clone Repository", which will open the window below.
In the default option tab "Repository URL", it is sufficient to paste the copied url in the corresponding "URL:" box. The "Directory:" will automatically pre-compile, but the user can change it. In particular, they should make sure that the name identifies the forked repository (_e.g._, SimPathsFork).
Alternatively, if the user has connected their GitHub account to the IDE, by clicking on the option "GitHub" (the second in the left column), the repository will automatically appear in the list of the user's repository and can be selected from there.
![image](https://www.dropbox.com/scl/fi/scw9ycgx64vg7yrpap20l/Capture-d-cran-2025-07-16-17.17.40.png?rlkey=usmv7q2xu7w4uo0zhewsyz73t&st=ve8m0oxw&raw=1)
Once cloned, the repository will appear in the Projects list of IntelliJ IDEA, where it can be open by simply clicking on it. The landing page will be as the one below. By default, the current branch is set to `main`, from which the user should switch to `develop` by clicking on it and then "Checkout" (see image below).
![image](https://www.dropbox.com/scl/fi/q2p7hhkhqa36g4pjgxev2/Capture-d-cran-2025-07-17-11.42.05.png?rlkey=xk1tl7a073clo9kwp9yte3bku&st=jjz7svem&raw=1)
**GitHub Desktop**
On the GitHub Desktop homepage, select "Clone Repository...". Depending on the operating system and whether it is the first time GitHub Desktop is opened, this option can be selected in different ways. For example, at the first use of GitHub Desktop on macOS, the option would appear (second) on a main list as "Clone a Repository from the Internet...". Regardless, when clicking on it, the following tab will appear, from which the user can select the forked repository called "user\_name/SimPaths". In the Local Path tab, it is necessary to give a name that is not already attributed to any other repository (_e.g._, "SimPathsFork"). For example, if the SimPaths repository has already been cloned without forking it, say, to test the model, the user will not be able to use simply "SimPaths" as a name. Once this is sorted out, the user can clone the repository by clicking on the blue "Clone" button.
![image](https://www.dropbox.com/scl/fi/ok4j3mp9hvlugrivtzdld/Capture-d-cran-2025-07-17-10.29.17.png?rlkey=jd43c3de2n8k1loh5sxlsqb3h&st=gv7r5b53&raw=1)
At the end of the cloning, an automatic message will pop up saying: _This repository is a fork. How do you plan to use it?_. The user should select the first option "To contribute to the parent project", and then "Continue". The landing page will be as the one below. By default, the "Current Branch" is set to `main`, from which the user should switch to `develop`. While it should automatically be up to date, it is always recommended to "Fetch origin" (at the righthand side of menu tab) to be sure that the branch is aligned with the latest updates. It is also important to keep the repo's branches up-to-date. Namely, from the forked repo on the user's account in GitHub browser, the user must simply click on "Sync fork" on the right before starting working on it to be sure the forked repo is up-to-date with the original one (see image below).
![image](https://www.dropbox.com/scl/fi/4o61fg7cpdqs7u731ffpk/Capture-d-cran-2025-07-23-18.28.07.png?rlkey=770zypkcps95yz5oncv9o0zbj&st=3lrexyzs&raw=1)
![image](https://www.dropbox.com/scl/fi/u7tqx50ets4iy3wrkldrh/Capture-d-cran-2025-07-17-11.21.50.png?rlkey=vwzh4zhqtfxgnjabb5gzy00pa&st=veeq21ls&raw=1)
Now that the forked repository has been created ("SimPathsFork" in our case), the user can open the project in the IDE. On the IntelliJ IDEA homepage, there are three buttons at the top-right corner. The user should click on the second one "Open". The window that opens allows selection of the folder of the forked repository, which will be located at the Local Path selected during the cloning. In our case, reading from the image above "Clone Repository", it will be /Users/UserName/Documents/GitHub/SimPathsFork. At this point, it is sufficient to select the folder and click on the blue button "Open". The user will land automatically on the project open on the `develop`branch.

At the end of these four steps, the user will have their forked repository under their GitHub account.

#### 2. Making Changes
1. From the develop branch in the new forked repository, the user should create a new branch devoted to the modifications they wish to make. Again, this can be done either from GitHub Desktop or directly from the IDE (IntelliJ IDEA). In any case, the branch should be named according to our [naming convention](https://github.com/centreformicrosimulation/SimPaths?tab=readme-ov-file#branch-naming-conventions). The first part of the name should indicate why that branch was created. For example, if the purpose is to fix a bug, this first part could be called "bug-fix". The following parts should get into the details of the broader objective of the branch indicated in the first part. Continuing with the same example, if the bug to fix is related to a specific class of the model, the second part of the name could be the name of the class. Every part of the name should be separated by a "/" symbol. Therefore, in our example, the branch would be called "bug-fix/class_name". While other details can be added as additional parts of the branch name (separated by the "/" symbol), we suggest to keep the branch names relatively short.
**IntelliJ IDEA**
In our forked project ("SimPathsFork" in our case), follow the exact same path illustrated to switch branch from `main` to `develop` (Section 1. "Forking SimPaths Repo"; point 4; second image). In this case, however, in the drop-down menu, select "+ New Branch...". In the small window that opens, rename the branch, make sure that the option "Checkout branch" is ticked, and then click on "Create". The user will land automatically on the new branch of the forked repository.
**GitHub Desktop**
On the GitHub Desktop homepage of the forked repository ("SimPathsFork" in our case), select "Current Branch" (second entry of the menu tab at the top) and then "New Branch". Ensure to _Create branch based on..._ "develop", as shown in the image below, and rename the branch properly (here, assuming to make a change that entails the addition of a new "ethnicity" variable, it is called "add-variable/ethnicity"). Then click the "Create Branch" blue button.
![image](https://www.dropbox.com/scl/fi/7ab8mdmzz3wlo9b44q4tl/Capture-d-cran-2025-07-18-11.06.18.png?rlkey=kdfeaioqjns1b31ykf21qy4em&st=t7oz6t8s&raw=1)
When opening the forked project on IntelliJ IDEA, it will be already set on the new `add-variable/ethnicity` branch.
Whether it is directly via IntelliJ IDEA or through GitHub, at the end of this first step, the user will be set in the IDE on their new branch of their forked repository, which is the starting point to make any change or modification.

2. At this point, the user is free to make the desired changes. When they are done, it is of paramount importance that the model is tested after the editing. If the model compiles and runs correctly without error messages, the user can proceed to the next and final step. 

#### 3. Committing Changes
Once all the modifications have been implemented and the model has been tested to function correctly, the updated version of the model can be made available to everyone. This is done via a two-step procedure. First, the changes must be committed, _i.e._, "sent" and fully integrated into the corresponding branch.[1](#footnote-1) After the commit, the newly published branch will contain all these modifications. Second, the branch must be merged, via a pull request, with the `develop` branch of the public repo centreformicrosimulation/SimPaths, so that everyone may access the updated version of the model. 
As in the previous points, this can be done either from GitHub Desktop or directly from the IDE (IntelliJ IDEA). For the sake of simplicity, in this case, only the procedure using GitHub Desktop is presented.

1. The GitHub Desktop homepage should look as follows.
![image](https://www.dropbox.com/scl/fi/yj6g7s2tv9svq56rhk0i6/Capture-d-cran-2025-07-23-17.49.27.png?rlkey=tl4p19noc3i0725gviybs4v0z&st=4wfgmk11&raw=1)
In the left column, all the modifications that have been made are listed. If we click on any of them, the actual changes appear on the righ-hand side of the window (red: what has been deleted; green: what has been added). Before committing the changes, it is very important to: i) untick any modifications that entail the upload of data (data cannot be uploaded on GitHub for confidentiality reasons); ii) add a relevant summary and description to the commit in the bottom-left corner. When both these operations are completed, the user is ready to commit the changes by clicking the blue button at the end of the page "Commit X files to branch-name". After committing, the branch should be published by clicking on "Publish branch" (third entry of the menu tab on the top).

2. At this point, the user should switch to GitHub on their browser and access the [Pull requests](https://github.com/centreformicrosimulation/SimPaths/pulls) section of centreformicrosimulation/SimPaths, where they shall select the green button "New pull request" on the right. Before being able to send the pull request, the user will be asked to choose the branches to compare, as illustrated below.
![image](https://www.dropbox.com/scl/fi/fqcpwa93rqgyyf6gaoeid/Capture-d-cran-2025-07-23-18.09.10.png?rlkey=qycxsye2t2pzk8cms4wwrrg7j&st=op2rc1t3&raw=1)
On the left-hand side, the base repository should always be set to centreformicrosimulation/SimPaths, and the branch on `develop`. On the right-hand side, the user should select their forked repository and the branch where they made all the changes. At this point, the changes will automatically appear underneath and the user will be able to click on the green button on the right "Create pull request". In the window that opens, the title and description will be precompiled from the commit. If they are already self-explanatory, the user can simply click again on the green button on the right "Create pull request" to complete the operation. At this point, an automatic system of tests will be launched to run the model on the server and double-check it works, but no actions are required by the user.
The last step is simply to add one or more reviewers in the "Reviewers" tab at the top right of the page. The reviewer(s) will receive a notification and can review the changes committed before merging them into the centreformicrosimulation/SimPaths repository.

## Future Use

Following the procedure presented in this page, any user should be able to carry out modifications to the model without any risk of jeopardising it. It is worth noting that, while Steps 2 and 3 must be followed for any new change, once the forked repository is created, it remains available for future use (_i.e._, it is not necessary to go through Step 1 again).

<a name="footnote-1">[1]</a> Committing changes only saves them locally; to "send" them to GitHub it is necessary to "push" changes.


***


# SimPathsStart Class

The [SimPathsStart](https://github.com/centreformicrosimulation/SimPaths/blob/main/src/main/java/simpaths/experiment/SimPathsStart.java) class is the entry point for running the SimPaths microsimulation model. It provides essential functionalities for initializing the simulation environment and offers methods for configuring simulation parameters, database setup, and user interactions.

## Overview

This class handles the following primary functionalities:

1. **Displaying a GUI:** Users can define startup processes, such as selecting policies, modifying policies, or rebuilding the database, using the dialog box presented by this class.

2. **Selecting simulation country and start year:** The class adjusts country and start year based on user's choice. 

3. **Starting the Simulation Engine:** It initializes the JAS-mine simulation engine, optionally creating and displaying a graphical user interface for the simulation.

4. **Selecting and Starting an Experiment:** The `buildExperiment` method configures various components of the SimPaths model, including the model itself, a collector, and an observer.

5. **Creating Database Tables:** The `createDatabaseTables` method facilitates the creation of initial and donor population database tables based on user choices.

## Methods and Functionality

### `main` Method

The `main` method serves as the entry point for running the SimPaths microsimulation model. It initializes simulation parameters, displays a GUI, and starts the JAS-mine simulation engine.

### `buildExperiment` Method

This method is called by the JAS-mine simulation engine to configure the components of the SimPaths model, including the model itself, a collector, and an observer.

### `runGUIdialog` Method

The `runGUIdialog` method allows users to define startup processes for the simulation through a dialog box. Options include running the GUI, selecting policies, modifying policies, and rebuilding the database.

### `createDatabaseTables` Method

This method is responsible for creating database tables required for the simulation. Users can choose to create initial population tables, donor population tables, or both, thus setting up the necessary database environment.

### `chooseCountryAndStartYear` Method

This method displays a GUI for selecting the country and starting year for the simulation. Users make choices via combo-boxes, and the selected values set the simulation's country and starting year. Additionally, the method saves these choices to an Excel file for future use.

### `constructAggregatePopulationCSVfile(Country country)` Method

This method constructs a CSV file by aggregating data from multiple UKMOD/EUROMOD output text files for a specific country. It extracts relevant columns and creates a CSV file that serves as input data for the creation of donor database tables.

### `createInitialDatabaseTablesFromCSVfile(Country country)` Method

This method builds initial population database tables from initial population CSV files. These tables represent the initial population for a specific country and starting year and are foundational for running simulations in the JAS-mine model.

### `populateDonorTaxUnitTables(Country country)` Method

This method populates donor tax unit tables with data from UKMOD/EUROMOD. It gathers information on gross and net income, demographic characteristics and benefits and stores it in the database. The method calculates various attributes related to tax units and adds them to the database tables.

## Usage

The `SimPathsStart` class is used for configuring and initiating the SimPaths microsimulation model. It allows users to define the simulation environment, select policies, and set up the necessary database for the simulation.

For detailed information on the SimPaths microsimulation model's implementation, please refer to the `SimPathsModel.java` class, which contains the core code of the model.
