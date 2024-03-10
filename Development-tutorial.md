# 1. Environment building
See [here](https://github.com/i-SAS/i-SAS_documentation/wiki/Usage-tutorial#1-environment-building)

# 2. Develop Subpackages
## 1.1 Choose sub package template
<u>**Classification of sub packages**</u>

|No.|Template name|role|
|:--:|:--:|:--:|
|1|[i-SAS_SensorModeler-template](https://github.com/i-SAS/i-SAS_SensorModeler-template)|To map the sensor to the structural model
|2|[i-SAS_SensorSimulator-template](https://github.com/i-SAS/i-SAS_SensorSimulator-template)|To simulate measurement values (e.g. add measurement noise)
|3|[i-SAS_SensorController-template](https://github.com/i-SAS/i-SAS_SensorController-template)|To control measurement equipment and get measurement values
|4|[i-SAS_StructuralModeler-template](https://github.com/i-SAS/i-SAS_StructuralModeler-template)|To create/import/convert structural model
|5|[i-SAS_AnalysisSolver-template](https://github.com/i-SAS/i-SAS_AnalysisSolver-template)|To analyze something from measurement and calculated results
|6|i-SAS_Optimizer-template (To Be Added)|To optimize something (e.g. sensor locations)
|7|[i-SAS_Visualizer_template](https://github.com/i-SAS/i-SAS_Visualizer-template)|To visualize measurement and calculated results


---


## 1.2 Create New repository of sub package based on the chosen template
Create the repository as shown on [this page](https://github.com/i-SAS/i-SAS_documentation/wiki/Developement)

## 1.3 Clone repository to local
Clone the repository from remote to local as shown on [this page](https://github.com/i-SAS/i-SAS_documentation/wiki/Building-Environment)

Enter the following command in command prompt to clone remote repository to local.
```
$ git clone {URL (e.g. https://github.com/i-SAS/i-SAS_Interface.git)}
```

## 1.4 Create new working branch
[Rule of branch management](https://giso-lab.kibe.la/shared/entries/78aa41ff-d094-402e-8a7a-dac504c38a0b)


* Identify the branch that exists.
```
$ git branch -a
```
* Move to an existing branch.
```
$ git checkout {branch_name}
```
* Create new branch from the branch you're on.
```
$ git checkout -m feature/example
```

## 2.5 Execute test code
After coding, enter the following command in docker container.

Check for code conventions violations
```
# flake8
```
Execute unittest
```
# python -m unittest
```

## 2.6 Commit and create pull request
Reflect local change to remote repository

Open command prompt, and enter the following commands
```
$ git add {target directory}
if you are in the target directory,
$ git add .
```
```
$ git commit -m "commit message (e.g. change package name)"
```

```
$ git push origin HEAD
```
↑ this command will push local change to current branch on remote repository,  
  so it is recommended that you check the current branch before pushing using `git branch -a`.