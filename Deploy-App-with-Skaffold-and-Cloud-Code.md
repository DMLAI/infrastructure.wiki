# Deploy-App Documentation

## Prepare App for Deployment

1. ### Dockerfile

   *Written using a stack of instructions. This is the first thing your container reads. For basic jobs, you will not need to alter this file. Best practices here: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/*

<img src="/Users/home/Library/Application Support/typora-user-images/Screen Shot 2019-12-12 at 1.53.57 PM.png" alt="Screen Shot 2019-12-12 at 1.53.57 PM" style="zoom: 33%;" />


# Deploy-App Documentation

## Prepare App for Deployment

1. ### Dockerfile

   *Written using a stack of instructions. This is the first thing your container reads. For basic jobs, you will not need to alter this file. Best practices here: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/*

<img src="/Users/home/Library/Application Support/typora-user-images/Screen Shot 2019-12-12 at 1.53.57 PM.png" alt="Screen Shot 2019-12-12 at 1.53.57 PM" style="zoom: 33%;" />



2. ### Update requirements for your app -> Requirements.txt

<img src="/Users/home/Library/Application Support/typora-user-images/Screen Shot 2019-12-12 at 1.31.34 PM.png" alt="Screen Shot 2019-12-12 at 1.31.34 PM" style="zoom:33%;" />

Add the python packages you need to run your file. Retrieve them from your current python environment like so: 

`			pip freeze > requirements.txt`

3. ### Update docker_entrypoint.sh file

*This entrypoint file is written using normal terminal commands*

![Screen Shot 2019-12-12 at 1.30.45 PM](/Users/home/Documents/writings/workbench/image_files/Screen Shot 2019-12-12 at 1.30.45 PM.png)

Line 8: Add name of your repo: git clone {YOUR_REPO_HERE}

Line 10: Change directory to your repo folder: cd {REPO_DIRECTORY}

Line 16: Change the python file you wish to run:

PYTHONPATH=/data/{REPO_DIRECTORY} python -m {your_file.py}



4. ### Update skaffold.yaml

   **Note to developers:** We can create certain .yaml profiles for dmlai group, specific to what kind of job is being run CPU/GPU, volumes used.

   <img src="/Users/home/Documents/writings/workbench/image_files/Screen Shot 2019-12-12 at 1.46.08 PM.png" alt="Screen Shot 2019-12-12 at 1.46.08 PM" style="zoom:33%;" />



*Cloud Code in VSCode creates this through their deployment profile wizard.*

*Follow it.*

<img src="/Users/home/Documents/writings/workbench/image_files/Screen Shot 2019-12-12 at 3.02.43 PM.png" alt="Screen Shot 2019-12-12 at 3.02.43 PM" style="zoom:33%;" />



Edit or make a new one.

<img src="/Users/home/Documents/writings/workbench/image_files/Screen Shot 2019-12-12 at 3.03.46 PM.png" alt="Screen Shot 2019-12-12 at 3.03.46 PM" style="zoom:33%;" />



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

![Screen Shot 2019-12-12 at 3.13.55 PM](/Users/home/Documents/writings/workbench/image_files/Screen Shot 2019-12-12 at 3.13.55 PM.png)



Follow the link and enable the cloud build API on your Google Cloud Project.

<img src="/Users/home/Documents/writings/workbench/image_files/Screen Shot 2019-12-12 at 3.19.56 PM.png" alt="Screen Shot 2019-12-12 at 3.19.56 PM" style="zoom:33%;" />

### Create Authentication

#### Deploy Error #2

https://cloud.google.com/kubernetes-engine/docs/tutorials/authenticating-to-cloud-platform#create_a_container_cluster



1. Make service account for your GCP project
2. Download a key in .json format
3. use kubectl to create a secret

The "read-gas-key" tag should be the same as the "secretName" in your convert.deployment.yaml file.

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



