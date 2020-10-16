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
if the repository is **project**,
```
$ docker-compose run --service-ports --rm project
```
else if the repository is **sub package**,
```
$ docker-compose run --rm package
```
(For details, please refer to the README of each repository.)

Other options for run command are following:
```
Usage:
    docker-compose run [options] SERVICE

Options:
    -d, --detach          Detached mode: Run container in the background, print
                          new container name.
    --name NAME           Assign a name to the container
    --entrypoint CMD      Override the entrypoint of the image.
    -e KEY=VAL            Set an environment variable (can be used multiple times)
    -l, --label KEY=VAL   Add or override a label (can be used multiple times)
    -u, --user=""         Run as specified username or uid
    --no-deps             Don't start linked services.
    --rm                  Remove container after run. Ignored in detached mode.
    -p, --publish=[]      Publish a container's port(s) to the host
    --service-ports       Run command with the service's ports enabled and mapped
                          to the host.
    --use-aliases         Use the service's network aliases in the network(s) the
                          container connects to.
    -v, --volume=[]       Bind mount a volume (default [])
    -T                    Disable pseudo-tty allocation. By default `docker-compose run`
                          allocates a TTY.
    -w, --workdir=""      Working directory inside the container
```

You can use `exit` command to leave this virtual environment.
# Python
## python
Python is an interpreted, high-level, general-purpose programming language. 
## Python on Docker
When you're in virtual environment, you can use python which is defined in `Dockerfile`.
You can run python file like this:
```
$ python {file_name}.py
```