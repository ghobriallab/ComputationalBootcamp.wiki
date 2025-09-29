# Docker

_**Why docker?**_

Docker is the ultimate form of reproducible code. It is essential a mini-virtual machine that can be created on any computer with a specific set of environmental variables and R or Python versions/packages. It should, in theory, allow anyone to run any code you write in exactly the same way (and, visa versa, anyone else's code). It takes the concept of a reproducible conda environment even further by allowing the OS upwards to be re-created. It also offers unique advantages to you the analyst during your project.

## Docker overview

[Helpful Video.](https://www.youtube.com/watch?v=DQdB7wFEygo)

Docker

- __Images__ = the _recipe_ - contains ingredients/instructions, tech/runtimes/tools etc
- __Containers__ = the _meal_ - made from the recipe; multiple contains can be made from the same docker image
- Importantly, these are all built from _text files_ which are included in the GitHub repo for you project. So, this means that not only is all your code visible, the machine you used to run it can be re-created perfectly from the text files. It's all about reproducibility. 


## Setting up Docker

- Install (see [Setting up a VM](https://github.com/ghobriallab/ComputationalBootcamp/wiki/Setting-up-a-VM#install-basic-python-and-r-versions-simplest). 
- `docker --version`

To run docker, you need a `Dockerfile` in a project dir and a `compose.yml`. 

One way to format this in the context of a GitHub repo is seen in [this example](https://github.com/ghobriallab/Bootcamp-example-repo/tree/main).
```bash
scripts
notebooks
containers
    compose.yml
    image_dir
        Dockerfile
```

### Dockerfile

- The "recipe"
- When saving, note there is no file suffix i.e. `.txt`. It's just `Dockerfile`.
- Sets up docker extension for IDE, RStudio/PyCharm
- Dockerfile
  - `FROM`
    - Start of every Docker file
    - Selects base image (starting point)
    - IDE Docker extension prompts
    - i.e. [https://hub.docker.com/r/jupyter/datascience-notebook](https://hub.docker.com/r/jupyter/datascience-notebook)
  - `WORKDIR` = where code will be
    - is set when image is first built
    - `working_dir` in `compose.yml` overrides the default working directory set in the Dockerfile when containers are started with docker compose.
  - `RUN`  = install dependencies (individually i.e. `pip install` or via a file i.e. .json
    - *Layer caching* (ability to check if already present in cache vs re-running) accelerates
  - `COPY` = copies code/files into Container
    - Can exclude large files with `.dockerignore`
    - Jacobo didn’t bother with this, was just running IDEs within image
  - `CMD` is code ran actually within the running container, unlike `RUN` which occurs during construction
    - Can only have a single `CMD` line per Dockerfile
- Build image
  - `docker build -t image_name dir_with_dockerfile/`
- Running container
  - `docker run -p 9000:9000 image_name`
  - `-p` is for port forwarding, bridge between computer and container

An example Dockerfile
```bash
FROM jupyter/datascience-notebook

USER root
RUN apt update

RUN pip install anndata scanpy umap-learn leidenalg igraph 
RUN pip install seaborn --upgrade

USER userid
WORKDIR /workspace
```

### Docker Compose (`compose.yml`).

- Seperate i.e. frontend/backend or different environments/packages - into a multi-container application
- Tells different containers how to work together in full application (in other words, lets you tunnel into multiple R and/or Py environments at the same time).
- `compose.yml`
  - `services` = containers to run
  - There are several elements to the `image: jupyter:latest` jupyter notebook image
- Importantly, you have to replace the `NB_USER`, `NB_UID` and `NB_GID` with VM-specific values, accessed via running `whoami`, `id -u` and `id -g`, respectively.
- `volume`, Docker Volume
  - Where state and data for different containers are stored when closed (and used to store data between containers)
- Then simply run `docker compose up`  within this dir
- Then close with `docker compose down`

Example `compose.ynml`:
```yaml
services:
    jupyter:
        image: jupyter:latest
        profiles:
          - jupyter
        build:
          context: ./jupyter_env
          dockerfile: Dockerfile
        container_name: jupyter
        #volumes for this docker file
        #I suspect should be more specific to each project? let's try no first
        volumes:
          - ../../:/workspace
        user: 'root'
        ports:
          - "8888:8888"
        environment:
          - ENABLE_JUPYTER_LAB=yes
          - JUPYTER_TOKEN=123
          #these elements are KEY - this allows the user (custom to each indiv
          #to have permission to edit w/in jupyter
          - NB_USER=foster #on VM, see `whoami`
          - NB_UID=24797 #user id, more important, see `id -u` in VM
          - NB_GID=1015 #group id `id -g`
          - CHOWN_HOME=yes
        working_dir: /workspace
```

### Working directory 

`working_dir` setting defines the default directory where commands will run inside the container

```yaml
services:
  analysis:
    working_dir: /data
```
- equivalent to running `cd /data` when you first enter the container

### Volume mounts

In Docker, volumes allow data to persist beyond the container's lifecycle and enable sharing data between the host machine and containers. In your compose.yml file, volumes are defined like this:

```yaml
services:
  analysis:
    volumes:
      - /host/path**:**/container/path
```
- Left side (`/host/path`): Directory path on your VM/host machine
- Right side (`/container/path`): Where that directory appears inside the container

## Running Docker 

### Building new images

Before you can run, you need to build the containers fron the images
```bash
#i.e.
docker build -t myapp1:latest ./app1
#if you want to re-build a container from a new file
docker build --no-cache -t mycontainer:latest ./image_dir
```

### 1. Start the Docker environment
```bash
# Navigate to the directory containing compose.yml
cd path/to/repository/containers

# Start one services defined in compose.yml
docker compose up -d jupyter
docker compose up -d rstudio
#note this is defined in `service` within the .yml 

# Start all servies (name)
docker compose up -d jupyter rstudio
```

## 2. Check running containers

`docker ps`

This shows all containers defined in your compose.yml and their status.

## 3. Accessing Jupyter

Get the Jupyter URL (look for a URL with a token)

`docker logs jupyter_env`

On local machine, tunnel as normal

`gcloud compute ssh kfoster-vm1 --zone=us-east1-d -- -L 8888:localhost:8888` 

Input: `http://localhost:8888/tree`

Password is defined in `compose.yml`

```bash
environment:
- PASSWORD=123
```

## 4. Entering and switching between containers

```bash
# Enter a bash shell in a specific container
docker compose exec [service-name] bash
# For example, if your service is called "analysis"
docker compose exec jupyter bash

# detach via CTRL+P followed by CTRL+Q
```

## 5. Regarding volumes and working directory

You likely need to modify the `compose.yml` file to:

- Point volume mounts to directories that exist on your VM
- Ensure working directories are set correctly

```yaml
services:
  analysis:
    volumes:
      - /home/your-username/data:/data
      - /home/your-username/results:/results
    working_dir: /data
```


## 6. Stopping the environment

Stop manually

`docker stop jupyter_env spatial_env`

Remove container (removes volumes)

`docker rm jupyter_env spatial_env`

## Running a GPU inside Docker

Requires additional setup, both within your GPU VM and in the `compose.yml`

### On the VM

- https://github.com/NVIDIA/nvidia-container-toolkit?tab=readme-ov-file
- https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

```bash
cd ~/

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
    
sed -i -e '/experimental/ s/^#//g' /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update

sudo apt-get install -y nvidia-container-toolkit

sudo nvidia-ctk runtime configure --runtime=docker

sudo systemctl restart docker

sudo docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi

# can then launch as normal
docker compose exec cellpose_gpu python -c "import torch; print(torch.cuda.is_available())"
```

### Dockerfile

- can stay the same

### `.yml` modification

```bash
    jupyter_gpu:
#        ...
        working_dir: /workspace
        **deploy:
            resources:
                reservations:
                    devices:
                    - driver: nvidia
                      count: all
                      capabilities: [gpu]
        runtime: nvidia  # This ensures GPU access**
```

### Testing 
`docker run --rm --runtime=nvidia --gpus all gpu_image nvidia-smi`
`docker run --rm --runtime=nvidia --gpus all jupyter_scvi nvidia-smi`