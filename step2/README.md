# Step 2: Transformation
All commands detailed in this file were executed from the folder it is in (```step2```).

## Docker image
For this step, we built our own docker image with ```tippecanoe``` installed. Its associated Dockerfile is named ```Dockerfile2``` and is located at the root of this folder. A few things to note about the dockerfile:
- Unlike step 1, the creation of the ```transformation``` folder is a layer in the dockerfile instead of a command written in a yaml file.
- ```tippecanoe``` is installed from its zipped 2.75.1 release found on [the tippecanoe github](https://github.com/felt/tippecanoe/releases/tag/2.75.1), which was the latest release at the time we wrote the dockerfile.
- ```unzip``` is installed to unzip the above zipped release.
- The ```apt-get install -y build-essential``` layer is there to have ```make``` installed.
- The layers ```RUN apt-get install libsqlite3-dev``` and ```RUN apt-get install zlib1g-dev``` install necessary libraries for the ```make```commands to install ```tippecanoe``` without error (they were found through trial and error).

In order to build the image locally, we ran the following command:

```docker build . -f Dockerfile2 --platform linux/amd64 -t europe-west1-docker.pkg.dev/mptc-external-1/cs2025/tippecanoe-group3:v1```

Similarly to step 1:
- We specified the ```linux/amd64``` architecture to match that of the google cloud cluster.
- The image's name is prefixed with the path of the location where we want to push it on the private registry (```europe-west1-docker.pkg.dev/mptc-external-1/cs2025/```).
- We specifically gave a version number to the image through a tag (```:v1``` at the end of the name) so that it would be easier for Kubernetes job to pull it.

After successfully building this image locally, we pushed it on the lab's private registry with the following command:

```docker push europe-west1-docker.pkg.dev/mptc-external-1/cs2025/tippecanoe-group3:v1```

## Kubernetes job
To create the required job for this step, we wrote the ```job-step2-transform.yaml``` file located at the root of this folder. The ```tippecanoe``` command which the docker image should run is provided by the job and is written in the yaml file under the ```command``` keyword, with its arguments under the ```args``` keyword (one argument per dash). In order to create the job on the cluster, we ran the command:

```kubectl create -f job-step2-transform.yaml -n group3```

Similarly to step 1:
- The ```-n group3``` option in the command was used to create the job within our group's namespace.
- In the yaml file, we set the ```imagePullPolicy``` to always to solve some errors we faced early on (back when we worked with our own docker image on this step) where the image couldn't be pulled.
- In the yaml file, we specified a ```securityContext``` as per the instructions.
- In the yaml file, we specified a volume linked to the ```gis-pvc``` persistent volume claim, named ```gis-data``` and mounted on the ```/mount_path``` path, as per the instructions.