# Setting up VM

1. Click on Compute Engine → VM instances → Create Instance
   - Select a consistent obvious name: i.e. initials, purpose etc
2. Region: `us-east1 (South Carolina)`; Zone: does not matter but may vary given task i.e. GPU
3. Select computational specs, i.e. N1. Memory and CPU can be changed later.
4. `OS and storage` -> `Change` → `Boot Disk` section. You will need to make some changes here. 
   - The default type is *New balanced persistent disk*. This is supposed to give a boost in performance but is not worth the extra cost, so should be changed. Change *Type* to `*Standard persistent disk*`. **DO NOT** select _balanced persistent disks_. Only select standard disks. Balanced persistent disks are expensive.
   - The default Size of 10Gb will be too small for most users. The Boot Disk is where you install all your packages etc. `250Gb` is a good starting point for this. Click *Change* to edit these.
5. Additional disks
   - Recommend a `500 GB` additional disk, `*Standard persistent disk` ,*
   - You can additional additional disks to a VM later. However, if you delete a VM, the disks will persist. If you are iterating creating/deleting new VMs, ensure you delete your old disks.
   - **Remember you can mount buckets** to read/write on them if you don't need them in high demand (thousands of operations per second).
6. Under  `*Security*` → change Service account to `*Allow access to all Cloud APIs*`. This helps to solve issues accessing data from storage buckets etc.
7. Good practice is to stop your VMs when you are done working on them. _Can be expensive_.
8. If creating a GPU machine
   - Machine type: any n1 machine, add NVIDIA Tesla P100 (16GB GPU RAM).
   - Note that if you choose the **a2-highgpu** machine type (which has a more powerful GPU), you can’t change to a different machine type, nor can you decrease the number of GPUs attached, very inconvenient.
   - __Setting up a VM with a GPU requires additional steps, see below__

# Accessing a VM

1. Ensure VM is on

## Via Google Cloud Website

**Do this once at least**, before anything else so the user is created.

Click the box that says `SSH`, opens VM terminal window

## Via Terminal and Visual Code

This guide explains how to connect to the VM running on a Google Cloud Platform (GCP) VM, including SSH key setup, port forwarding, and user authentication.

### Prerequisites

- [`gcloud` CLI](https://cloud.google.com/sdk/docs/install-sdk) installed and configured **in your local machine**
- Access to the GCP project containing the VM
- VM with RStudio Server installed and running

### Step 1: Create SSH Keys in your local machine (Only once)

First, generate a new SSH key pair specifically for GCP connections:

```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com" -f ~/.ssh/gcp_my_key
```

When prompted, enter a passphrase (recommended for security): The text below is an example.
```
broadandmorescience!
```

Verify the key was created:
```bash
cat ~/.ssh/gcp_my_key.pub
```

### Step 2: Add SSH Key to GCP Project (Only once)

Add your public SSH key to the project metadata so it can be used on all VMs. Type the code below **in your local machine**.

```bash
# Add SSH key to specific project metadata
gcloud compute project-info add-metadata --project=YOUR_PROJECT_ID --metadata-from-file ssh-keys=<(gcloud compute project-info describe --project=YOUR_PROJECT_ID --format="value(commonInstanceMetadata.items[key=ssh-keys].value)" && echo "your-username:$(cat ~/.ssh/gcp_my_key.pub)")
```

Replace:
- `YOUR_PROJECT_ID` with your actual GCP project ID
- `your-username` with your desired username for the VM

### Step 3: Check connection

Connect to the VM first to verify RStudio Server is running, type this code **in your local machine**:

```bash
gcloud compute ssh USERNAME@VM_NAME --ssh-key-file=~/.ssh/gcp_my_key  --project=YOUR_PROJECT_ID --zone=YOUR_ZONE --tunnel-through-iap
```

Replace:
- `USERNAME` with your Broad username 
- `VM_NAME` with your VM instance name
- `YOUR_PROJECT_ID` with your GCP project ID  
- `YOUR_ZONE` with the VM's zone (e.g., us-east1-d)

### Step 4: Create a password for your VM (if using Rstudio)

You should be now connected to the VM. RStudio Server requires a system user account. Create one on the VM:

```bash
sudo passwd your-username
```

### Step 5: Connect VS Code

- Start the tunnel (run locally). Pick a free local port (example: 2222). Keep this connection alive.

```bash
gcloud compute start-iap-tunnel $VM_NAME 22 \
  --local-host-port=localhost:2222 \
  --zone=$ZONE \
  --project=$YOUR_PROJECT_ID \
  --verbosity=warning
```

- Add a short SSH host entry to `~/.ssh/config` so VS Code can reuse your key:

`$ZONE` being the google zone where machine is, you can check that in the VM console and it is something like `us-east1-b`.

```
Host wolf.ghobrial-smm-progression
  HostName $VM_NAME.$ZONE.$YOUR_PROJECT_ID
  IdentityFile ~/.ssh/gcp_my_key
  ProxyCommand gcloud compute start-iap-tunnel $VM_NAME %p --listen-on-stdin --project=$YOUR_PROJECT_ID --zone=$ZONE --verbosity=warning
  User $USERNAME
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
  ForwardAgent yes
```

- In VS Code install the Remote - SSH extension, then choose **Remote-SSH: Connect to Host...** → `gce-iap-instance`.

Keep the IAP tunnel running while VS Code is connected. To run the tunnel in background, use a terminal multiplexer (tmux/screen) or in another VS Code windows.

If you prefer not to create a tunnel manually, the Cloud Code extension can also help manage IAP connections.

### Security Notes

- Always use IAP tunneling (`--tunnel-through-iap`) for secure connections
- Use strong passwords for VM user accounts
- Consider using SSH key passphrases
- Regularly rotate SSH keys and passwords
- Don't expose RStudio Server directly to the internet


# Setup VM for practical use

Navigate to VM, then Details, then launch `ssh` (authorize when pops up)

Within the VM, these code chunks, with your user ID, authorising/confirming when appropriate

## General purpose-tools

```bash
# install git
sudo apt update
sudo apt install git
git -help

# singularity/apptainer
sudo apt update
sudo apt install -y wget
cd /tmp
wget https://github.com/apptainer/apptainer/releases/download/v1.3.4/apptainer_1.3.4_amd64.deb
sudo apt install -y ./apptainer_1.3.4_amd64.deb
singularity –version
rm apptainer_1.3.4_amd64.deb 

sudo apt-get install -y \
    software-properties-common \
    dirmngr \
    wget \
    git \
    curl \
    gdebi-core \
    build-essential \
    libssl-dev \
    libcurl4-openssl-dev \
    libxml2-dev \
    libgit2-dev \
    libfontconfig1-dev \
    libharfbuzz-dev \
    libfribidi-dev \
    libfreetype6-dev \
    libpng-dev \
    libtiff5-dev \
    libjpeg-dev \
    libmagick++-dev \
    librsvg2-dev \
    libwebp-dev \
    libpoppler-cpp-dev \
    libtesseract-dev \
    libleptonica-dev \
    tesseract-ocr-eng \
    libgdal-dev \
    libproj-dev \
    libgeos-dev \
    libudunits2-dev \
    netcdf-bin \
    libnetcdf-dev
```

## External disks

Format and mount 
```bash
# Check if disk is visible to system (returns disk location
sudo lsblk
# Format the disk (assuming it's /dev/sdb) - if not, replace with the correct location
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb
# Create a mount point
sudo mkdir -p /mnt/disks/data
# Mount the disk
sudo mount -o discard,defaults /dev/sdb /mnt/disks/data
# Set permissions
sudo chmod a+w /mnt/disks/data
```

Then, for permanent mounting (survives reboots):
```bash
# Get the UUID of the disk
sudo blkid /dev/sdb
# Add to /etc/fstab
echo UUID=`sudo blkid -s UUID -o value /dev/sdb` /mnt/disks/data ext4 discard,defaults,nofail 0 2 | sudo tee -a /etc/fstab
```

## Mount buckets

### 🛠️ Step 1: Install `gcsfuse`

On **Debian/Ubuntu-based systems**:

```bash
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt gcsfuse-bullseye main" \
  | sudo tee /etc/apt/sources.list.d/gcsfuse.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg \
  | sudo tee /usr/share/keyrings/cloud.google.gpg > /dev/null
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud-google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud-google.gpg] http://packages.cloud.google.com/apt gcsfuse-bullseye main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list
sudo apt update
sudo apt install gcsfuse
```

> 🔗 Official guide: [Installing gcsfuse](https://github.com/GoogleCloudPlatform/gcsfuse/blob/master/docs/installing.md)

### 🗂️ Step 2: Mount the Native Data Bucket

Mount the bucket (this is an example for AMRF data) to a local directory:

```bash
mkdir -p ~/dwh
gcsfuse --implicit-dirs ghobrial-amrf ~/dwh
```

Now, data will be accessible at `~/dwh/`.

To see all the available buckets go to [ghobrial-data-warehouse](https://console.cloud.google.com/storage/browser?inv=1&invt=Ab1Q1g&project=ghobrial-data-warehouse).


## Mamba/conda

```bash
# as conda env can get quite large, install in your external disk
cd /mnt/disks/data
# mamba
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh 
bash Miniforge3-Linux-x86_64.sh
echo 'export PATH="$HOME/miniforge3/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
alias conda="mamba"
conda init 
#/mnt/disks/data/miniforge3
#close then re-open the SSH window
```

## Pixi (optional package manager by project)

Recommended to use Pixi to install Nextflow and other packages you may need. 

From your $HOME directory: `curl -fsSL https://pixi.sh/install.sh | sh`. Follow instruction to source your bashrc and have `pixi` command ready.

From the repository root:

```bash
pixi install
pixi shell
```

This gathers dependencies and drops you into an environment with Nextflow and other tools installed.

## Nextflow

```bash
# nextflow
sudo apt install zip
curl -s https://get.sdkman.io | bash
source "/home/userid/.sdkman/bin/sdkman-init.sh"
sdk install java 17.0.10-tem
#also install to the external disk
cd /mnt/disks/data
curl -s https://get.nextflow.io | bash
chmod +x nextflow
mkdir -p $HOME/.local/bin/
mv nextflow $HOME/.local/bin/

```

## GitHub authentication

See [here](https://github.com/ghobriallab/ComputationalBootcamp/wiki/Setting-up-GitHub).

## Docker

* Instructions found online [here](https://docs.docker.com/engine/install/debian/)
* Ensure install onto remote disk

```bash
# Docker
#remove previous versions for potential conflicts, may return nothing
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done

# Set up Docker's apt repository:

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install latest packages:
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Now make images install onto the remote disk ###############
# Check if the disk is already mounted
df -h | grep /mnt/disks/data
#Stop the Docker service before making changes:
sudo systemctl stop docker
#Create a Docker configuration directory:
sudo mkdir -p /etc/docker
#Create or edit the Docker daemon configuration file to change the data root:
sudo tee /etc/docker/daemon.json <<EOF
{
  "data-root": "/mnt/disks/data/docker"
}
EOF
#Create the Docker directory on your mounted disk:
sudo mkdir -p /mnt/disks/data/docker
#Start Docker service:
sudo systemctl start docker
sudo systemctl status docker
# Verify Docker is using the correct data directory
sudo docker info | grep "Docker Root Dir"

#close and re-open SHH around here somewhere

# Verify installation
sudo docker run hello-world

# To allow running just `docker ...` etc
sudo usermod -aG docker $USER
newgrp docker

# and ofc pip
sudo apt-get install python3-pip

# should be able to now run
docker --help
```

[Potentially, may need post-installation instructions to run as *non-root user*](https://docs.docker.com/engine/install/linux-postinstall/).  But if can run `docker --help` okay, don't worry.

### GPU Machine setup

Machine type: 

- any n1 machine, add NVIDIA Tesla P100 (16GB GPU RAM).
- Note that if you choose the a2-highgpu machine type (which has a more powerful GPU), you can’t change to a different machine type, nor can you decrease the number of GPUs attached, very inconvenient.
- To run GPU code you need to install additional specialised CUDA driver

### Install NVIDIA GPU Drivers

- See here: https://cloud.google.com/compute/docs/gpus/install-drivers-gpu

0. Do this in your external drive
```bash
cd /mnt/disks/data
```

1. Stop the Ops Agent

```bash
sudo systemctl stop google-cloud-ops-agent
```

2. Ensure that Python 3 is installed on your operating system.

3. Download the installation script.

```bash
curl -L https://github.com/GoogleCloudPlatform/compute-gpu-installation/releases/download/cuda-installer-v1.2.0/cuda_installer.pyz --output cuda_installer.pyz
```

4. Run the installation script.

```bash
sudo python3 cuda_installer.pyz install_driver
```

- The script takes some time to run.
- It will restart your VM.
- If the VM restarts, __run the script again to continue the installation__.

5. Verify the installation. See [[Verify the GPU driver install](https://cloud.google.com/compute/docs/gpus/install-drivers-gpu#verify-driver-install)](https://cloud.google.com/compute/docs/gpus/install-drivers-gpu#verify-driver-install).
`sudo nvidia-smi`

6. You can also use this tool to install the CUDA Toolkit. To install the CUDA Toolkit, run the following command:

```
sudo python3 cuda_installer.pyz install_cuda
```

This script might take at least 30 minutes to run. It will restart your VM. If the VM restarts, run the script again to continue the installation.

7. Verify the CUDA toolkit installation.

```
sudo python3 cuda_installer.pyz verify_cuda
```

8. See [Docker](https://github.com/ghobriallab/ComputationalBootcamp/wiki/Setting-up-Docker) page!
* Extra steps, beyond simply editing the compose.yml

Test in python
```bash
pip install torch
# Verify GPU
python -c "import torch; print(torch.cuda.is_available())"
```


## Install basic Python and R versions (simplest)

With mamba/conda

```bash
# Python generic analysis i.e. scanpy
mamba create -n python_generic python=3.9 jupyterlab -c conda-forge
pip install notebook
#scanpy
conda install -c conda-forge scanpy python-igraph leidenalg

# R generic, it could have some limitations.
mamba create -n R-4.2.3 -y -c conda-forge r-base=4.2.3 rstudio-desktop r-tidyverse
#installing more R libraries
#mamba install -y -c conda-forge -c bioconda -c defaults bioconductor-dada2
```

`base-r` directly from linux package manager, it could have some limitations.

```bash
sudo apt install r-base
sudo apt install gdebi-core
wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2024.12.1-563-amd64.deb
sudo gdebi rstudio-server-2024.12.1-563-amd64.deb
```

### Native R installation (Recommended)

To expect best performance, install R following POSIT best practices.

```bash
export R_VERSION=4.5.1
curl -O https://cdn.posit.co/r/debian-12/pkgs/r-${R_VERSION}_1_$(dpkg --print-architecture).deb
sudo apt-get update
sudo apt-get install ./r-${R_VERSION}_1_$(dpkg --print-architecture).deb
/opt/R/${R_VERSION}/bin/R --version
sudo ln -s /opt/R/${R_VERSION}/bin/R /usr/local/bin/R
sudo ln -s /opt/R/${R_VERSION}/bin/Rscript /usr/local/bin/Rscript

# Set R_HOME for all users
echo "Setting R_HOME environment variable for all users..."
echo "R_HOME=/opt/R/${R_VERSION}" | sudo tee -a /etc/environment
echo "PATH=\"/opt/R/${R_VERSION}/bin:\$PATH\"" | sudo tee -a /etc/environment

# Also set in /etc/profile for shell sessions
echo "# R environment variables" | sudo tee -a /etc/profile
echo "export R_HOME=/opt/R/${R_VERSION}" | sudo tee -a /etc/profile
echo "export PATH=\"/opt/R/${R_VERSION}/bin:\$PATH\"" | sudo tee -a /etc/profile

# Test R startup to see if Rprofile.site is loaded
echo "Testing R startup to verify Rprofile.site loading..."
/opt/R/${R_VERSION}/bin/R --version
```

Configure your package manager to install **faster packages**:

```bash
# Create the Rprofile.site file
sudo cat > /opt/R/${R_VERSION}/lib/R/etc/Rprofile.site << 'EOF'
local({
  # Set Posit Package Manager as primary CRAN mirror
  options(repos = c(
    CRAN = "https://packagemanager.posit.co/cran/__linux__/bookworm/latest",
    BIOC = "https://packagemanager.posit.co/bioconductor/latest"
  ))
  
  # Configure Bioconductor
  options(BioC_mirror = "https://packagemanager.posit.co/bioconductor/latest")
  
  # Set download method for better reliability
  options(download.file.method = "libcurl")
  
  # Increase timeout for large packages
  options(timeout = 300)
  
  # Enable parallel package installation
  options(Ncpus = parallel::detectCores())
})
EOF
```

### Jupyter

```bash
# Cloud
conda activate py_generic
jupyter notebook --no-browser --port=8888
jupyter notebook --no-browser --port=8888 --NotebookApp.token='123'
#Note the assigned port
```
On _local machine, open Terminal_
```bash
# Local
#Will reflect local port also http://localhost:8888/tree
#Can also access above via link
gcloud compute ssh USERNAME@VM_NAME --project=YOUR_PROJECT_ID --ssh-key-file=~/.ssh/gcp_my_key --zone=YOUR_ZONE --tunnel-through-iap -- -L 8888:localhost:8888
```

### RStudio

```bash
# Download and install RStudio Server
echo "Downloading RStudio Server..."
RSTUDIO_VERSION="2025.09.0-387"
wget -q https://download2.rstudio.org/server/jammy/amd64/rstudio-server-${RSTUDIO_VERSION}-amd64.deb

echo "Installing RStudio Server..."
sudo gdebi -n rstudio-server-${RSTUDIO_VERSION}-amd64.deb
# Create RStudio users group
sudo groupadd -f rstudio_users

# Start and enable RStudio Server
echo "Starting RStudio Server..."
systemctl enable rstudio-server
systemctl start rstudio-server

```

within conda: [https://github.com/grst/rstudio-server-conda](https://github.com/grst/rstudio-server-conda)

### Connect to Rstudio with Port Forwarding

Now you can disconnect typing **exit** or open a new terminal. Connect to the VM with port forwarding to access RStudio Server locally:

```bash
# Connect using the new SSH key with port forwarding
gcloud compute ssh USERNAME@VM_NAME --project=YOUR_PROJECT_ID --ssh-key-file=~/.ssh/gcp_my_key --zone=YOUR_ZONE --tunnel-through-iap -- -L 8787:localhost:8787
```

Replace:
- `USERNAME` with your Broad username 
- `VM_NAME` with your VM instance name
- `YOUR_PROJECT_ID` with your GCP project ID  
- `YOUR_ZONE` with the VM's zone (e.g., us-east1-d)

**Access RStudio Server in Browser**

Once the SSH connection with port forwarding is established:

1. Open your web browser
2. Navigate to: `http://localhost:8787`
3. Login with:
   - **Username**: The username you created on the VM
   - **Password**: The password you set for that user
