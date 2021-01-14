<div>
<img align="right" src="https://github.com/the-maux/Chartboard/raw/develop/src/chartboard/docs/ressources/logo-chartboard.svg" width="300" height="200" />

### Overview 

- [Deploy on Cloud]()
    - [AWS]()
    - [Openshift]()
    - [Azure]()
    - [GCP]()
    - [kubernetes]()
- [Docker]()
    - [Build from source]()
    - [DockerHub]()
</div>

-----------

## Deploy&Execute on cloud :cloud: 

This section is dedicated to show how to deploy quickly, on your favorite cloud provider  
Chartboard support AWS / Openshift / Azure / GCP / K8s

### How to deploy on AWS
  
```shell
# From sources git source
$ eb init -p docker chartboard-aws
$ eb create --single
$ eb status
$ eb open
```

### How to deploy on Openshift
  
```shell
# From docker hub
$ oc new-app themaux/chartboard
# Update the config_layout.yaml  & properties.json
$ oc apply -f ./helm/chartboard-charts-deploy/manifests/chartboard-ops/charts/config/templates/chartboard-configmap.yaml
```

### How to deploy on Azure
  
```shell
```

### How to deploy on GCP

```shell
# Go to GCP cloud shell
$ git clone https://github.com/the-maux/Chartboard.git
$ gcloud app deploy
# Connect throw your instance with SSH (or scp the right files :D)
# Update the config_layout.yaml & properties.json
```

### How to deploy on clusters kubernets with helm
  
```shell
# Build helm package
$ helm package ./helm/chartboard-charts-template/python3-chartboard --save=false -d ./helm/charts/chartboard-charts-deploy
# Build deployment helm template
$ mkdir manifests
$ helm template --values chartboard_helm.yaml --name chartboard  --output-dir ./manifests .
# Deploy manifest
$ oc apply -R -f ./manifests || helm install --name chartboard MY_PATH_ENVIRONMENT
```

## How to use with docker :whale:

It's a non-root bitnami/python3.8 image

### From source
  
```shell
$ docker build -t chartboard:local .
$ docker run -p 8080:8080 chartboard:local
```
### From docker hub
  
```shell
$ docker pull themaux/chartboard
$ docker run -p 8080:8080 themaux/chartboard
```

#### Choose the right image

- Mode full
- Light mode
- Production
- Mode full
- Light mode  
     1 - In Dockerfile, comment line 3 `RUN apt-get update && apt-get install redis-server -y`  
     2 - In entrypoint.sh, comment line 2 `nohup redis-server &`  
     3 - Change the value *REDIS_HOST* & *REDIS_PASSWORD* in the chartboard/Config/properties.json  