# VS Code Setup for GCP Remote Development

## Prerequisites

### Step 0: Enable GitHub Copilot (Broad Institute Users)
1. Add your Broad email to your GitHub account
2. Log into your Broad email and join the "github-copilot-authorized-users" group at https://groups.google.com/
3. Follow instructions at http://broad.io/github

### Step 1: Install Required Software
1. Install [[VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)
2. Install VS Code extensions:
   - **Remote - SSH** (ms-vscode-remote.remote-ssh)
   - **GitHub Copilot** (GitHub.copilot)
   - **Jupyter** (ms-toolsai.jupyter) - optional, for notebook support
   - **Docker** (ms-azuretools.vscode-docker) - optional

## Setting Up GCP Remote Access

### Step 2: Get Your VM Instance IDs

For each GCP VM you want to access, run this command on your **local machine**:

```bash
gcloud compute instances describe VM_NAME --project=PROJECT_NAME --zone=ZONE --format='get(id)'
```

Example:
```bash
gcloud compute instances describe kf-si-gpu1 --project=ghobrial-spatial-immunotherapy --zone=us-east1-d --format='get(id)'
# Output: 5622948990588831587
```

### Step 3: Configure SSH

Create or edit `~/.ssh/config` on your **local machine**:

```bash
# Create the file if it doesn't exist
mkdir -p ~/.ssh
nano ~/.ssh/config
```

Add a block for each VM:

```ssh
Host VM_NICKNAME
    HostName VM_NAME
    ProxyCommand gcloud compute start-iap-tunnel VM_NAME %p --listen-on-stdin --project=PROJECT_NAME --zone=ZONE
    User YOUR_USERNAME
    IdentitiesOnly yes
    IdentityFile ~/.ssh/google_compute_engine
```

**Example configuration:**

```ssh
Host kf-si-gpu1
    HostName kf-si-gpu1
    ProxyCommand gcloud compute start-iap-tunnel kf-si-gpu1 %p --listen-on-stdin --project=ghobrial-spatial-immunotherapy --zone=us-east1-d
    User foster
    IdentitiesOnly yes
    IdentityFile ~/.ssh/google_compute_engine

Host kf-si-basic1
    HostName kf-si-basic1
    ProxyCommand gcloud compute start-iap-tunnel kf-si-basic1 %p --listen-on-stdin --project=ghobrial-spatial-immunotherapy --zone=us-east1-b
    User foster
    IdentitiesOnly yes
    IdentityFile ~/.ssh/google_compute_engine
```

Save and set permissions:
```bash
chmod 600 ~/.ssh/config
```

### Step 4: Ensure SSH Keys Exist

If you don't have GCP SSH keys, generate them:

```bash
gcloud compute config-ssh --project=YOUR_PROJECT_NAME
```

### Step 5: Connect in VS Code

1. Press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux)
2. Type "Remote-SSH: Connect to Host"
3. Select your VM from the list (e.g., `kf-si-gpu1`)
4. VS Code will open a new window connected to your VM

### Troubleshooting

If you run into issues accessing via VS Code, see [here](https://github.com/ghobriallab/ComputationalBootcamp/wiki/Troubleshooting-VS-Code-Access).

## Working with Docker Containers & Jupyter

### Start Your Container

Once connected to the VM in VS Code, open a terminal and run:

```bash
cd ~/pipeline/containers
docker compose up -d dockywocky
docker ps  # verify it's running
```

### Access Jupyter Server

**Option A: Use Jupyter in VS Code**
1. Open a `.ipynb` file
2. Click "Select Kernel" → "Existing Jupyter Server"
3. Enter: `http://localhost:8888`

**Option B: Forward Port to Browser**
1. Press `Cmd+Shift+P` → "Forward a Port"
2. Enter `8888`
3. Open `http://localhost:8888` in your browser

## Troubleshooting

- **Permission denied errors**: Ensure SSH keys exist (`ls -la ~/.ssh/google_compute_*`)
- **Connection timeout**: Verify VM is running and zone/project are correct
- **Port already in use**: Check if another process is using port 8888

---

**Note:** Port forwarding happens automatically through VS Code Remote-SSH. You no longer need separate `gcloud compute ssh` tunnel commands.