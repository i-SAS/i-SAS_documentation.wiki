# 1. Environment building

Both developers and users of i-SAS need to install the following tools.

## 1.1 Git
Git is a distributed version-control system for tracking changes in source code during software development. It is designed for coordinating work among programmers.
You can check if the installation was successful with the following command.
```
$ git --version
git version 2.20.1
```

### For windows
Install **Git for Windows** from [Git for Windows](https://gitforwindows.org)
Use of `Git Bash` is recommended.

### For macOS
Git is already installed on macOS

### For Linux
Open **Terminal** and install **Git** with below command
```
$ sudo apt install git
```

## 1.2 Docker
Docker is a products that use OS-level virtualization to deliver software in packages called containers. Containers are isolated from one another and bundle their own software, libraries and configuration files.

### For windows  
* Install **Docker Desktop for Windows** from [docker hub](https://hub.docker.com/editions/community/docker-ce-desktop-windows/)

### For macOS 
* Install **Docker Desktop for Mac** from [docker hub](https://hub.docker.com/editions/community/docker-ce-desktop-mac)

### For Linux 
* Install **Docker for Linux** from [docker hub](https://docs.docker.com/engine/install/)

# 2. Clone and run

Here we use [i-SAS project-template](https://github.com/i-SAS/i-SAS_project-template) as an example to run the i-SAS program.
A more concise explanation can be found in [the top README](https://github.com/i-SAS/i-SAS_project-template/blob/master/README.md) and [development/README](https://github.com/i-SAS/i-SAS_project-template/blob/master/development/README.md).

## 2.1 Cloning a repository
Get a copy of an existing Git repository by the following command.
```
git clone git@github.com:i-SAS/i-SAS_project-template.git
```

## 2.2 Build and run image
Make sure you’re in the project directory in a terminal using the `cd` command.
```
cd i-SAS_project-template/development
```

Copy and modify .env according to your environment before building the docker image.
```
$ cp .env{.example,}
```

Run the following command to build an image from `Dockerfile` and `docker-compose.yml`:
```
$ DOCKER_BUILDKIT=1 docker build --ssh default . -t isas_project-template:development
```
Once you have run this command, you don't need to run it a second time.
Then, run this image as a container and enter the virtual environment with this command:
```
$ docker-compose run -p 8888:8888 --rm project
```
In the container, you can run i-SAS program.

You can use `exit` command to leave this virtual environment.
```
$ exit
```

## 2.3 Run notebook
Notebook allows you to interactively check the behavior of your program.

Execute the following command in the container,　and access the localhost URL output to console by the browser.
```
jupyter notebook --ip=0.0.0.0 --allow-root --no-browser --port=8888
```

# 3. Configs
Text files (YAML format)
- **project config**: Configuration data about the whole project.
- **service config**: Configuration data about the one service.

Project repository
```
/i-SAS_project-{project_name}  # Managed on GitHub
 ├─ development/
 │  ├─ cfg/
 │  │  └─ service.yml
 │  └─ ...
 └─ system/
    ├─ project_base/
    │  ├─ cfg/
    │  │  └─project.yml
    │  └─ ...
    └─ ...
```


## Config

### project config [Text file (YAML format)]
Configuration data about the whole project.
- Path: `{project_repository}/system/project_base/cfg/project.yml`

*Example*

```yaml

```

### service config [Text file (YAML format)]
Configuration data about the one service.
- Path: `{project_repository}/development/cfg/service.yml`

*Example*

```yaml

```