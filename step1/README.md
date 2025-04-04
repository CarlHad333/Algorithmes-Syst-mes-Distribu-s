# Step 1: Extraction
All commands detailed in this file were executed from the folder it is in (```step1```).

## Docker image
For this step, at first, we built our own docker image dedicated to downloading files through ```wget```. Its associated Dockerfile is named ```Dockerfile``` and is located at the root of this folder. Even though we ended up not using it in the end, workng on it turned out to be very useful practice for step 2. In order to build the image locally, we ran the following command:

```docker build . --platform linux/amd64 -t europe-west1-docker.pkg.dev/mptc-external-1/cs2025/geojson-downloader-group3:v1```

A few things to note in this command:
- We specified the ```linux/amd64``` architecture to match that of the google cloud cluster because we ran into problems when the image was built locally from a group member's Mac computer.
- The image's name is prefixed with the path of the location where we want to push it on the private registry (```europe-west1-docker.pkg.dev/mptc-external-1/cs2025/```).
- We specifically gave a version number to the image through a tag (```:v1``` at the end of the name) so that it would be easier for Kubernetes job to pull it.

After successfully building this image locally, we pushed it on the lab's private registry with the following command:

```docker push europe-west1-docker.pkg.dev/mptc-external-1/cs2025/geojson-downloader-group3:v1```

In our first few trials on this step, we managed to use this image properly, though we eventually moved on to using ```curlimages/curl:latest``` from the public docker registry, as suggested by the instructions.

## Kubernetes job
To create the required job for this step, we wrote the ```job-step1-download-geojson.yaml``` file located at the root of this folder. The ```wget``` command which specifies what the docker image should dowload is provided by the job and is written in the yaml file under the ```command``` keyword. In order to create the job on the cluster, we ran the command:

```kubectl create -f job-step1-download-geojson.yaml -n group3```

A few things to note:
- The ```-n group3``` option in the command was used to create the job within our group's namespace.
- In the yaml file, we set the ```imagePullPolicy``` to always to solve some errors we faced early on (back when we worked with our own docker image on this step) where the image couldn't be pulled.
- In the yaml file, our syntax for the ```command``` was inspired from the first answer on [this stackoverflow page](https://stackoverflow.com/questions/70293194/chain-multiple-arguments-args-in-kubernetes). The command creates the ```extraction``` folder, then runs a ```curl``` command to download the geojson file in it.
- In the yaml file, we specified a ```securityContext``` as per the instructions.
- In the yaml file, we specified a volume linked to the ```gis-pvc``` persistent volume claim, named ```gis-data``` and mounted on the ```/mount_path``` path, as per the instructions.