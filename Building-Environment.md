# GitHub
## git
Git is a distributed version-control system for tracking changes in source code during software development. It is designed for coordinating work among programmers.
If it's not already installed, Follow the instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install git.

## Cloning a repository
If you want to get a copy of an existing Git repository the command you need is `git clone <url>`.
For example, if you want to clone i-SAS_documentation repository, you can do so like this:
```
$ git clone https://github.com/i-SAS/i-SAS_documentation.git
```
You can get this URL here:
![cloning](image/Building_Environment/clone.png)

# Docker
## Docker
Docker is a  products that use OS-level virtualization to deliver software in packages called containers. Containers are isolated from one another and bundle their own software, libraries and configuration files.
If it's not already installed, Follow the instructions [here](https://www.docker.com/products/docker-desktop) to install Docker.
## Build and run image
Make sure you’re in the project directory in a terminal using the `cd` command. Run the following command to build an image from `Dockerfile` and `docker-compose.yml`:
```
$ docker-compose build
```
Once you have run this command, you don't need to run it a second time.
Then, run this image as a container and enter the virtual environment with this command:
<!--
docker-compose run　{image_name}
--service-ports
-->
```
$ docker-compose run --service-ports --rm project
```
You can use `exit` command to leave this virtual environment.
# Python
<!--
about python
-->
## Python on Docker
When you're in virtual environment, you can use python which is defined in `Dockerfile`.
You can run python file like this:
```
$ python {file_name}.py
```