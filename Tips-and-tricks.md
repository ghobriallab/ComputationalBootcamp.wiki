## General advice

* Keep all software and data in your external drive.
* Turn off the VM at the end of every day.
* Always push to github before you turn off the VM.
* Be extremely careful of any Google/AI suggestion that includes __*`git reset --hard HEAD~1`*__. This can irreversibly delete files from your Git backups.
* You can edit text files directly in the command line with `vim` or `nano`. 
* For an example repo with Docker and some generic notebooks, see [here](https://github.com/ghobriallab/Bootcamp-example-repo/blob/main/containers/jupyter_env/Dockerfile)

## Helpful code snippets

```bash

# bash hacks

du -sh ./ #size of dir
find . -name 'mystring*' #find file
du -hs *miniforge3 #size of dir
#rename all files in a dir
for file in *substr_replace*.tiff; do
    if [[ -f "$file" ]]; then
        newname="${file/substr_replace/new_substr}"
        mv "$file" "$newname"
        echo "Renamed: $file -> $newname"
    fi
done
#check dir permissions (usually write error)
ls -ld my_dir
#change dir permissions
sudo chown userid my_directory
#if do get permission errors, can usually run via `sudo`. but be careful as this will nuke anything


# Google cloud practicalities

#set gcloud project
gcloud auth login
gcloud config set project dfci-ghobriallab-gcp
#tunnel into a running docker container
gcloud compute ssh vm-id --project=project-id --zone=us-east1-b --tunnel-through-iap -- -L 8888:localhost:8888
#when you tunnel into an R, ensure you first run 
setwd('/workspace/')


# GitHub

#Pull and update repo from GitHub (see below)
git clone git@github.com:kanefos/repo_id.git
git fetch origin
git pull origin main 
#push
git add .
git commit -m "Changes made through Jupyter container"
git push
#large files, push to github via `git lfs`
#Install
curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
sudo apt-get install git-lfs
git lfs --version
#Pull files vs pointers (non-json 133B files w/in link)
git lfs pull


# Conda

jupyter notebook --no-browser --port=8888 --NotebookApp.token='123'
jupyter lab --no-browser --port=8888 --NotebookApp.token='123'


# Docker 

#get user info for Docker
id -u
id -g
#build new downloaded
#reset
docker build --no-cache -t mycontainer:latest ./image_dir
#cd repo/containers
docker compose up -d jupyter rstudio #-d = in background
docker stop jupyter rstudio #stop
docker rm jupyter rstudio #remove volumes
docker rm -f jupyter #stop and remove volumes !!!
#code within
docker compose exec sptl bash
#run non-jupyer image bash
docker compose run --rm mcd_to_tif bash
#view/delete images
docker images
docker rmi image_id
#run default (clean) w/ more functionality in bash sesh, beinging in dir
docker run --rm -it --user root -v "$SAMPLE_DIR":/sample_dir cellpose_gpu:latest bash
# If error including
failed to solve: failed to register layer: ....... file exists
#run:
sudo systemctl restart docker
sudo docker build --no-cache -t imcpy:latest ./jupyter_env


# Check you have GPUs working okay
python -c "import torch; print(torch.cuda.is_available())"
python -c "import tensorflow as tf; print(tf.test.is_gpu_available())"


# Nextflow
nextflow run pipeline_name --resume session_id
#find session_id: `nextflow log`
#i.e. c37923fc-96ba-43d9-b41f-cae41fa54721


# IDE local (can be kept running
#Jupyter 
gcloud compute ssh userid --zone=us-east1-b -- -L 8888:localhost:8888
#VM tunneling
#can tunnel into two containers on 8888 ports on different VMs via
8889:8888 #[local:remote]


# Keep bash sessions ongoing via `screen`
#Start a new screen session
screen -S name
#If running GPU/Docker images
export NVIDIA_VISIBLE_DEVICES=all
export NVIDIA_DRIVER_CAPABILITIES=compute,utility
docker run --rm --user root cellpose_gpu:latest python -c "import torch; print(torch.cuda.is_available())"
#Run code
# To detach without killing:
Press Ctrl+A followed by D
#view screens
screen -ls
#Re-enter screen
screen -r name
#Remove specific session
screen -X -S name quit 
#Delete all
pkill screen 

```

## Moving data

Move to/from buckets
```bash
# 2. Copy a single file from Google Cloud Storage to your VM
gsutil cp gs://your-bucket-name/path/to/file /path/on/your/vm/

# 3. Copy multiple files or an entire directory
gsutil cp gs://your-bucket-name/path/to/directory/* /path/on/your/vm/

# 4. Recursively copy an entire directory and its contents
gsutil -m cp -r gs://your-bucket-name/path/to/directory /path/on/your/vm/
```

Move between VMs
```bash
# within vm1 where data is present
gcloud compute scp --recurse projects/FLEX/data  foster@kfoster-gpu:/home/uni
x/foster/projects/FLEX
```

Some other approaches
```bash

# Buckets
# bucket dir/mv
gsutil ls gs://00_inbox/CDS/
gsutil mkdir gs://00_inbox/CDS/VisiumHD_SecondTrial_images
#copy from bucket to vm or visa-versa
gsutil -m cp -r gs://your-bucket-name/*.txt /path/on/your/vm/ #local vs bucket
gsutil -m cp -r /mnt/disks/data/IMC-SMM_SWM-June2025 gs://00_inbox/CDS/
#local to vm
gcloud compute scp ~/Desktop/sptl/README.md foster@kfoster2:/home/foster/
gcloud compute scp ~/Downloads/CDS_Q054_Post_HE042925_Q054_X004_1.ome_Series5.tif foster@kfoster2:/mnt/disks/data/Xenium/Xenium_5K_batch1_images/
# Move between VM
#within vm1 where data is present
gcloud compute scp --recurse projects/FLEX/out foster@kfoster-gpu:/home/unix/foster/projects/FLEX
#vm to local
gcloud compute scp --recurse foster@kfoster2:/mnt/disks/data/VisiumHD/visium_images_tmp/ ~/Desktop
gcloud compute scp --recurse gs://00_inbox/CDS/file ~/Desktop
#vm to vm
rsync
```

## Project best practicalities

__Romanos SP__

1. Prepare ahead, print intuitive labels, & minimize need for hand-writing during or after the experiment (labels or notes). Take pictures of the vials you are thawing and of the reagents you use.
   - The wrong vial or tube is sometimes used before it is difficult to tell what the tube contains. A hand-written “1” on the tube is not a great way to label it.

2. Be very careful with contamination and cross-contamination.
   - For example, crossing over from one vial to another, or pipetting too vigorously causing droplets to move from one well to another, or not properly cleaning your pipettes and bench, can lead to cDNA contamination in a scRNA-seq experiment.

3. Be very careful with pre-analytical variables (i.e., what happened to your sample before you touched it) and batching.
   - For example, if all your post-treatment samples were treated differently than your pre-treatment samples, it may be difficult to draw conclusions from your experiment.

4. Be very careful with other people’s data.
   - For example, the CCLE team messed up their CNV calls on MM cell lines, which led us to consider cell lines as non-1q+ when they were 1q+.

5. Be very careful with other people’s metadata.
   - For example, an individual listed as female may express RPS4YI.

6. Spend time understanding your samples and sample IDs.
   - For example, a sample may have replicates, but not all replicates may have the same CaTissue ID; or a BM sample and a PB sample may have the same CaTissue ID.

7. Know your cohort inside and out.
   - For example, know how many patients, samples, specimens, and libraries are in your cohort. If the numbers in a particular analysis are different, ask why and if it is correct, report who is being filtered out and why. If you can, count the data points in your plots; do you see as many as you should?

8. Everything in the manuscript, including figures AND “numbers” should be reproducible in a script.
   - For example, if in the Results you report 23 patients participated in a particular analysis, have a piece of code in your script that obtains this number directly from the data. Also, try not to edit figures on PowerPoint or Illustrator – this is not reproducible.

9. Have 1 folder per project, not more. Structure that folder in a clear, intuitive way: data, scripts, results.
   - For example, if someone asks you how you generated Figure 5B, you should be able to identify the input data for Fig. 5B, along with the code that generates it within a few minutes. Keep a separate script for each figure.

10. Think about consents ahead of time. 
   - What protocols are your samples from? Are you cleared to perform the particular sequencing assay on it? Are you allowed to share the data upon publication? You don’t want surprises. 

11. Be mindful about retconning experimental information.
   - For example, sample A with index SI-TT-G4 was supposed to be in lane 2, but was detected in lane 3, while sample B with index SI-TT-H4 was supposed to be in lane 3, but was detected in lane 2. In one instance, we were told the sample-index pairing was incorrect (i.e., sample A was indeed in lane 2 but with index SI-TT-H4, and vice versa); they were wrong. In another instance, we were told the sample-index pairing was correct, but the samples had been pooled incorrectly; they were wrong.

12. Keep in mind that a journal may edit or even replot your figures.
   - For example, Blood may replot your figures to adjust them to their editorial style. This process will introduce errors. 
Take a step back and ask yourself: What do I take away from this figure?


