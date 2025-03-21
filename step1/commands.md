# Step 1: Extraction
All commands detailed in this file were executed from the folder it is in (```step1```).

## Docker image
For this step, we built our own docker image dedicated to downloading files through ```wget```. Its associated Dockerfile is named ```Dockerfile``` and is located at the root of this folder. In order to build the image locally, we ran the following command:

```docker build . --platform linux/amd64 -t europe-west1-docker.pkg.dev/mptc-external-1/cs2025/geojson-downloader-group3:v1```

A few things to note:
- We specified the ```linux/amd64``` architecture to match that of the google cloud cluster because we ran into problems when the image was built locally from a Mac computer.
- The image's name contains the path of the location where we want to push it on the private registry.
- We specifically gave a version number to the image through a tag (```:v1```) so that it would be easier for Kubernetes job to pull it.

After successfully building this image locally, we pushed it on the lab's private registry with the following command:

```docker push europe-west1-docker.pkg.dev/mptc-external-1/cs2025/geojson-downloader-group3:v1```

## Kubernetes job
To create the required job for this step, we wrote the ```job-step1-download-geojson.yaml``` file located at the root of this folder. The ```wget``` command which specifies what our docker image should dowload is provided by the job and is written in the yaml file. In order to create the job on the cluster, we ran the command:

```kubectl create -f job-step1-download-geojson.yaml -n group3```

A few things to note:
- TODO