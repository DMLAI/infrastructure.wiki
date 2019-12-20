# Deploy-App Documentation

## Prepare App for Deployment




1. ### Dockerfile

   *Written using a stack of instructions. This is the first thing your container reads. For basic jobs, you will not need to alter this file. Best practices here: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/*

![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%201.53.57%20PM.png)






2. ### Update requirements for your app -> Requirements.txt

![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%201.31.34%20PM.png)

Add the python packages you need to run your file. Retrieve them from your current python environment like so: 

`			pip freeze > requirements.txt`





3. ### Update docker_entrypoint.sh file


*This entrypoint file is written using normal terminal commands*

![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%201.30.45%20PM.png)



Line 8: Add name of your repo: git clone {YOUR_REPO_HERE}

Line 10: Change directory to your repo folder: cd {REPO_DIRECTORY}

Line 16: Change the python file you wish to run:

PYTHONPATH=/data/{REPO_DIRECTORY} python -m {your_file.py}





4. ### Update skaffold.yaml

   **Note to developers:** We can create certain .yaml profiles for dmlai group, specific to what kind of job is being run CPU/GPU, volumes used.

![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%201.46.08%20PM.png)



*Cloud Code in VSCode creates this through their deployment profile wizard.*

*Follow it.*
![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%203.02.43%20PM.png)



Edit or make a new one.



![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%203.02.43%20PM.png)



Line 9: Change to your .py file name

Line 17: If using the vscode cloud build, keep cloud build

Line 20 : Change project-Id to your project ID: projectId: {YOUR-PROJECT-ID}

If you are running a job not through cloudbuild, you will have to write a different profile.





## Deploy App



Deploy app through Cloud Code






### Enable Cloud Build API

https://console.developers.google.com/apis/library/cloudbuild.googleapis.com





#### Deploy Error #1

If you just created a new profile to deploy your app, you may return an error:

![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%203.13.55%20PM.png)



Follow the link and enable the cloud build API on your Google Cloud Project.


![](https://raw.githubusercontent.com/DMLAI/infrastructure/master/wiki-images/Screen%20Shot%202019-12-12%20at%203.19.56%20PM.png)




### Create Authentication




#### Deploy Error #2

https://cloud.google.com/kubernetes-engine/docs/tutorials/authenticating-to-cloud-platform#create_a_container_cluster



1. Make service account for your GCP project
2. Download a key in .json format
3. use kubectl to create a secret



The "read-gcs-key" tag should be the same as the "secretName" in your convert.deployment.yaml file.



```p
kubectl create secret generic read-gcs-key --from-file=key.json=/private/var/secrets/key.json secret/read-gcs-key created
```



### Make gcloud clusters visible to local kubecutl

https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl

Run this command and it automatically updates local kubectl with the gcloud cluster endpoint

```P
gcloud container clusters get-credentials
```




View current context for kubectzl with

```P
kubectl config current-context
```



View your environment's kubeconfig

```
kubectl config view
```



