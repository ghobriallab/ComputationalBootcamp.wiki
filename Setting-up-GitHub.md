# GitHub

### Connecting git account and VM via SSH key

1. Generate an SSH key pair

```bash
# Generate a new SSH key pair
ssh-keygen -t ed25519 -C "userid@broadinstitute.org"

# Press Enter to save in the default location
# You can create a passphrase or leave it empty by pressing Enter again
```

2. Start the SSH agent and add your key

3. Copy your public key

```bash
# Start the SSH agent in the background
eval "$(ssh-agent -s)"

# Add your private key to the SSH agent
ssh-add ~/.ssh/id_ed25519

# Display your public key
cat ~/.ssh/id_ed25519.pub

# Copy the output (starts with "ssh-ed25519" and ends with your email)
```

4. Add the key to your GitHub account

5. Log in to GitHub in your browser
6. Click your profile photo in the top right corner
7. Go to Settings → SSH and GPG keys → New SSH key
8. Give your key a descriptive title (e.g., "Google Cloud VM")
9. Paste the public key you copied in the "Key" field
10. Click "Add SSH key"

11. Verify the connection

```bash
# Test your SSH connection to GitHub
ssh -T git@github.com

# You might see a warning about authenticity - type "yes" to continue
# You should see: "Hi username! You've successfully authenticated..."
```

6. Clone repositories using SSH

Now you can clone repositories using the SSH URL:

```bash
git clone git@github.com:username/repository.git
```

### Synchronize local repository

```bash
# Navigate to your local repository directory
cd path/to/repository
# Fetch all changes from the remote repository
git fetch origin
# Merge the changes into your local branch
git pull origin main
git pull origin master #or
```

If you've made any local changes that might conflict with the remote changes, you have a few options:

1. Commit your local changes first:

   ```bash
   git add .
   git commit -m "Your commit message"
   git pull origin main
   ```

2. Stash your changes temporarily:

   ```bash
   git stash
   git pull origin main
   git stash pop  # Reapply your changes
   ```

3. Force overwrite your local changes (be careful, this will discard your local changes):

   ```bash
   git fetch origin
   git reset --hard origin/main
   ```

### Push changes from VM to main

0. Set name

`git config --global [user.name](http://user.name/) "Kane"`

1. Check Your Current Status

```bash
git status
```

2. Add Changes to Staging Area

```bash
#add sepcific files
git add <filename>
```

To add all changed files:

```bash
git add .
```

3. Commit Your Changes

```bash
git commit -m "Your descriptive commit message here"
```

4. Ensure You're on the Main Branch

```bash
git checkout main
git checkout master
```

5. Push

`git push`

6. Pull Latest Changes (Recommended)

```bash
git pull origin main
```