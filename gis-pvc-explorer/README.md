# Rudimentary ```gis-pvc``` volume file explorer

This folder contains the ```deployment-explorer.yaml``` file, which can be used to get a rudimentary file explorer opened into the mounted volume used by our group's various .yaml files. In order to do so, a Kubernetes Deployment containing a sleeping pod was created from ```deployment-explorer.yaml``` with the following command:

```kubectl create -f deployment-explorer.yaml -n group3```

This step needed to be done only once. From now on, to open a terminal into the mounted volume, one must simply run the following commands in this order:
- ```kubectl get pod -n group3``` to display the pods running in our group's namespace. Recover the id of the pod corresponding to ```deployment-explorer.yaml```.
- ```kubectl exec -it <POD-ID> -n group3 -- ./bin/bash``` to open a terminal into the container. Replace ```<POD-ID>``` with the pod id recovered from the previous command. For example, the command could be ```kubectl exec -it manual-test-64f845ff98-m8xjt -n group3 -- ./bin/bash```.

This process was notably used to check that the right files and folders were created at the right places by our group's step 1 and 2 yaml files.