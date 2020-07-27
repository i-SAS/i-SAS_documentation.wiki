## Get Template Repository
Before you develop i-SAS subpackage, you can get template repositories.
After cloning a repository, you can rewrite its code.
The procedure to clone a repository is written [here](https://github.com/i-SAS/i-SAS_documentation/wiki/Building-Environment).

## Customize Template Repository

### Docker
We use docker to construct same development environment when we develop i-SAS.
You have to launch docker before develop i-SAS. How to use docker is written [here](https://github.com/i-SAS/i-SAS_documentation/wiki/Building-Environment).

### Poetry 
We use poetry to manage packages of python. The dependency among the packages is written in the `pyproject.toml`.
After finish developing i-SAS subpackage, you can use `poetry lock` command in terminal to rewrite `pyproject.toml`.
```
$ poetry lock
```

### flake8
To unify code convention, we follow flake8.
To check whether your code is compliant the code convention, you can use `flake8` command in a terminal.
```
$ flake8
```
If your code is wrong, the error message is displayed in terminal.
And if your code is correct, nothing is displayed.
![flake8]()
 
### test code
You have to write test codes to check whether your programs operate correctly.
You can modify test codes in template. And to check them, you can use `python -m unittest`command in terminal.
``` 
$python -m unittest
```
If programs operate correctly, the message is displayed as in the image below.

### documentation
We document an simple explanation of every packages we develop.
We use sphinx which is a tool of documentation and follow google style.
