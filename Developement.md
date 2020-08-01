## Create New Repository on Github
Before you develop i-SAS subpackage, you have to create a new repositories.
You can create it from top-right + button on github.

![create repositry](https://user-images.githubusercontent.com/63538609/89092775-be34d780-d3ef-11ea-959c-f2d8180b7a6d.png)

After create a new repository page is opened, you can input necessary informations as in the image below. Especially you can choose type of template which you want to develop packages.
![create repositry2](https://user-images.githubusercontent.com/63538609/89092779-c55be580-d3ef-11ea-9c95-6041110114cb.png)

## Customize Template Repository

### Virtual Environment
We use `docker` to construct same virtual development environment when we develop i-SAS.
You have to launch docker before develop i-SAS. How to use docker is written [here](https://github.com/i-SAS/i-SAS_documentation/wiki/Building-Environment).
Informations about image of docker are written in 'dockerfile' or 'docker-compose.yaml',and you can rewrite them if necessary.

### Package Management 
We use `poetry` to manage packages of python. The dependency among the packages is written in the `pyproject.toml`.
After finish developing i-SAS subpackage, you can use `poetry lock` command in terminal to rewrite `pyproject.toml`.
```
$ poetry lock
```

### Code Convention
To unify code convention, we follow `flake8`.
To check whether your code is compliant the code convention, you can use `flake8` command in a terminal.
```
$ flake8
```
If your code is wrong, the error message is displayed in terminal.
And if your code is correct, nothing is displayed.
![flake8](https://user-images.githubusercontent.com/63538609/89091944-88402500-d3e8-11ea-8cb0-0ae04d53dfd6.png)
 
### test code
You have to write test codes to check whether your programs operate correctly.
You can modify test codes in template. And to check them, you can use `python -m unittest`command in terminal.
``` 
$python -m unittest
```
If programs operate correctly, the message is displayed as in the image below.
![unittestT](https://user-images.githubusercontent.com/63538609/89091962-b0c81f00-d3e8-11ea-94b6-b421afbe06c0.png)
If programs don't operate correctly, you can fix them following message as in image below.
![unittestF](https://user-images.githubusercontent.com/63538609/89091961-ad349800-d3e8-11ea-8cbf-68cef20843e2.png)

### documentation
We document an simple explanation of every packages we develop.
We use sphinx which is a tool of documentation and follow google style.
And documents are managed in [API-documentation](https://i-sas.github.io/i-SAS_documentation/)

### Sharing Developed Package
When you finish developing package, you have to reflect the changes of your repository and send pull request to other member to share the package.
You can use commands as shown below:
```
$ git branch develop      # creating develop branch (you should avoid reflecting master branch immediately)
$ git checkout develop    # moving develop branch
$ git add .               # targeting to commit all changed file
$ git commit -m "message" # commit to local repository
$ git push origin develop # reflecting changes on remote develop repository
```


