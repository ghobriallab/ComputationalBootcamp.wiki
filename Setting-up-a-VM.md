## Google Cloud Virtual Machine Setup

Setting up VM

1. Click on Compute Engine → VM instances → Create Instance
   - Select a consistent obvious name: i.e. initials, purpose etc
2. Region: `us-east1 (South Carolina)`; Zone: does not matter but may vary given task i.e. GPU
3. Select computational specs, i.e. N1. Memory and CPU can be changed later.
4. `OS and storage` -> `Change` → `Boot Disk` section. You will need to make some changes here. 
   - The default type is *New balanced persistent disk*. This is supposed to give a boost in performance but is not worth the extra cost, so should be changed. Change *Type* to `*Standard persistent disk*`. **DO NOT** select _balanced persistent disks_. Only select standard disks. Balanced persistent disks are expensive.
   - The default Size of 10Gb will be too small for most users. The Boot Disk is where you install all your packages etc. `250Gb` is a good starting point for this. Click *Change* to edit these.
5. Additional disks
   - Recommend a `1000 GB` additional disk, `*Standard persistent disk` ,*
   - You can additional additional disks to a VM later. However, if you delete a VM, the disks will persist. If you are iterating creating/deleting new VMs, ensure you delete your old disks.
6. Under  `*Security*` → change Service account to `*Allow access to all Cloud APIs*`. This helps to solve issues accessing data from storage buckets etc.
7. Good practice is to stop your VMs when you are done working on them. _Can be expensive_.
8. If creating a GPU machine
   - Machine type: any n1 machine, add NVIDIA Tesla P100 (16GB GPU RAM).
   - Note that if you choose the **a2-highgpu** machine type (which has a more powerful GPU), you can’t change to a different machine type, nor can you decrease the number of GPUs attached, very inconvenient.

### **Access VM**

1. Ensure VM is on
2. Via Google Cloud Website: Click the box that says SSH, opens VM terminal window
3. Via terminal using SSH: 
   - `gcloud` terminal access to BM
     - Install
     - Login
     - Name: `userid`, Location: `us-east1-d` - or whereever
     - `gcloud compute ssh "instance-name" --zone="zone-name`"  - permission error

### Setup VM use

Navigate to VM, then Details, then launch `ssh` (authorize when pops up)

Within the VM:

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

sudo apt install -y htop
sudo apt-get install screen
sudo apt-get install unzip
sudo apt-get install tmux
sudo apt-get install nano
sudo apt-get install rsync
```

**Format and mount external disk**

```bash
# Check if disk is visible to system
sudo lsblk
# Format the disk (assuming it's /dev/sdb)
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb
# Create a mount point
sudo mkdir -p /mnt/disks/data
# Mount the disk
sudo mount -o discard,defaults /dev/sdb /mnt/disks/data
# Set permissions
sudo chmod a+w /mnt/disks/data
```

For permanent mounting (survives reboots):

```bash
# Get the UUID of the disk
sudo blkid /dev/sdb
# Add to /etc/fstab
echo UUID=`sudo blkid -s UUID -o value /dev/sdb` /mnt/disks/data ext4 discard,defaults,nofail 0 2 | sudo tee -a /etc/fstab
```

To move data to the larger disk:

- i.e. Store large files, databases, logs, etc. on your mounted disk

- (Use symbolic links if needed to redirect application data)

  ```bash
  # Example: Move a large directory to data disk
  sudo mv /var/large-directory /mnt/disks/data/
  sudo ln -s /mnt/disks/data/large-directory /var/large-directory
  ```

**Mamba/conda**

Install onto remote disk

```bash
# mamba
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh 
bash Miniforge3-Linux-x86_64.sh
echo 'export PATH="$HOME/miniforge3/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
alias conda="mamba"
conda init 
#/mnt/disks/data/miniforge3
#close then re-open
```

**Nextflow**

```bash
# nextflow
sudo apt install zip
curl -s https://get.sdkman.io | bash
source "/home/foster/.sdkman/bin/sdkman-init.sh"
sdk install java 17.0.10-tem
cd /mnt/disks/data
curl -s https://get.nextflow.io | bash
chmod +x nextflow
mkdir -p $HOME/.local/bin/
mv nextflow $HOME/.local/bin/

```

**[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21) authentication**

[[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21)](https://www.notion.so/[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21)-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21) 

[[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21)](https://www.notion.so/[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21)-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21) 

[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21) 

[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21) 

[GitHub](https://www.notion.so/GitHub-1bcb6f67982180dd845fc9e7de72e2f8?pvs=21) 

**Docker**

- Instructions here [https://docs.docker.com/engine/install/debian/](https://docs.docker.com/engine/install/debian/)
- Install onto remote disk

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

#clone and re-open bash around here somewhere

# Verify installation
sudo docker run hello-world

# To allow running just `docker ...` etc
sudo usermod -aG docker $USER
newgrp docker

# and ofc pip
sudo apt-get install python3-pip
```

- Post-installation instructions to run as *non-root user:*
  - [https://docs.docker.com/engine/install/linux-postinstall/](https://docs.docker.com/engine/install/linux-postinstall/)
  - But was able to run `docker --help` okay

### Python and R

With mamba/conda

```bash
# Python generic analysis i.e. scanpy
mamba create -n python_generic python=3.9 jupyterlab -c conda-forge
pip install notebook
#scanpy
conda install -c conda-forge scanpy python-igraph leidenalg

# R generic
mamba create -n R-4.2.3 -y -c conda-forge r-base=4.2.3 rstudio-desktop r-tidyverse
#installing more R libraries
#mamba install -y -c conda-forge -c bioconda -c defaults bioconductor-dada2

```

`base-r` directly

```bash
sudo apt install r-base
sudo apt install gdebi-core
wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2024.12.1-563-amd64.deb
sudo gdebi rstudio-server-2024.12.1-563-amd64.deb

```

### Jupyter

```bash
# Cloud
conda activate py_generic
jupyter notebook --no-browser --port=8888
jupyter notebook --no-browser --port=8888 --NotebookApp.token='123'
```

*Note the assigned port*

```bash
# Local
#Can also access above via link
gcloud compute ssh kfoster-vm1 --zone=us-east1-d -- -L 8888:localhost:8888
```

*Will reflect local port also:* [`http://localhost:8888/tree`](http://localhost:8888/tree) 

### RStudio

```bash
# VM
# Install
wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2024.12.1-563-amd64.deb
sudo gdebi rstudio-server-2024.12.1-563-amd64.deb

# Activate
gcloud compute ssh kfoster-vm1 --zone=us-east1-d -- -L 8787:localhost:8787
#prompts login ...
sudo adduser master
#https://medium.com/data-science/r-studio-server-on-google-cloud-dd69b8bff80b
```

within conda: [https://github.com/grst/rstudio-server-conda](https://github.com/grst/rstudio-server-conda)

## Broad VPN

- [https://broadinstitute.github.io/2024-09-20-unix-shell-lesson/](https://broadinstitute.github.io/2024-09-20-unix-shell-lesson/)
  - For VPN, need to input `sms` as second password initially, then get sent a code, re-enter it all
- Not sure how to open into Google Bucket (if possible)

## GPU

Machine type: 

- any n1 machine, add NVIDIA Tesla P100 (16GB GPU RAM).
- Note that if you choose the a2-highgpu machine type (which has a more powerful GPU), you can’t change to a different machine type, nor can you decrease the number of GPUs attached, very inconvenient.

To run NMF you need these in the environment

1. Signature Analyzer [https://github.com/getzlab/SignatureAnalyzer/tree/master](https://github.com/getzlab/SignatureAnalyzer/tree/master)
2. CUDA Drivers
   1. [[This guide](https://github.com/getzlab/SignatureAnalyzer/wiki/Setting-up-CUDA-Drivers)](https://github.com/getzlab/SignatureAnalyzer/wiki/Setting-up-CUDA-Drivers) is outdated, but shows the steps you need to take
   2. See up-to-date instructions here [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads)
   3. I had some compatibility issues here, where CUDA was working based on watch nvidia-smi output, but SA either didn’t use the GPU or hung indefinitely after running a while. For reference, CUDA 12.5 and 12.6 didn’t work in my case, and Junko’s working env had CUDA 12.2.

**Install NVIDIA GPU Drivers**

- https://cloud.google.com/compute/docs/gpus/install-drivers-gpu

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
   - If the VM restarts, run the script again to continue the installation.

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

8. To run inside **[Docker](https://www.notion.so/Docker-1bcb6f67982180ac8252f23d98e7ba00?pvs=21) images**, see [Docker](https://www.notion.so/Docker-1bcb6f67982180ac8252f23d98e7ba00?pvs=21) page!

   1. Extra steps, beyond simply editing the compose.yml

Test in python

```bash
# Install scVI with GPU support
pip install torch

# Verify GPU
python -c "import torch; print(torch.cuda.is_available())"
```

## Buckets

```bash
# 2. Copy a single file from Google Cloud Storage to your VM
gsutil cp gs://your-bucket-name/path/to/file /path/on/your/vm/

# 3. Copy multiple files or an entire directory
gsutil cp gs://your-bucket-name/path/to/directory/* /path/on/your/vm/

# 4. Recursively copy an entire directory and its contents
gsutil -m cp -r gs://your-bucket-name/path/to/directory /path/on/your/vm/
```

## Move betweem VM **(but buckets better)**

```bash
# within vm1 where data is present
gcloud compute scp --recurse projects/FLEX/data  foster@kfoster-gpu:/home/uni
x/foster/projects/FLEX

```