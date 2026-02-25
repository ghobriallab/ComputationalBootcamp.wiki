## Step 1: Print Your Public Key Locally
On your macOS machine, run:
`cat ~/.ssh/google_compute_engine.pub`
Copy the entire output (it should be a long string starting with ssh-rsa or similar).

## Step 2: Add It Remotely

On the remote host kf-sp-gpu1, create and edit the authorized_keys file:
`nano ~/.ssh/authorized_keys`

Paste your public key into the file, then:

* Press Ctrl + X
* Type Y to confirm
* Press Enter to save

## Step 3: Set Permissions

On the remote host, run:
```
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

## Step 4: Test the Connection

`ssh foster@kf-sp-gpu1`
From your local macOS machine:

You should now be able to connect without a password!