# Docker & Kubernetes Practical Work

A hands-on DevOps practical repository covering Docker containerization,
container management, storage, networking, Kubernetes orchestration,
deployment strategies, and Jenkins-based continuous deployment.

## Project Overview

This repository documents practical exercises completed using Windows,
Docker Desktop, Docker CLI, Kubernetes, kubectl, and Jenkins. The
exercises use a sample Flask application for Docker tasks and an NGINX
application for Kubernetes deployment and orchestration.

The work demonstrates how applications are packaged into containers, how
containers communicate and persist data, how Kubernetes manages
application workloads, and how a CI/CD pipeline automates Kubernetes
manifest deployment.

## Tools and Technologies

-   Docker Desktop and Docker CLI
-   Dockerfile and Docker Compose
-   Python and Flask
-   Docker volumes and networks
-   Kubernetes and kubectl
-   YAML Deployment and Service manifests
-   NGINX
-   Jenkins Pipeline
-   Windows PowerShell / Command Prompt

## Practical Tasks Covered

### 1. Docker Containerization

-   Prepared a sample Flask application.
-   Created a Dockerfile and requirements.txt.
-   Built a Docker image and ran the Flask application in a container.
-   Checked the running container and application.

### 2. Docker Containers, Images, and Compose

-   Listed Docker containers and images.
-   Practised stopping, starting, and removing containers.
-   Tagged Docker images and pushed an image to Docker Hub.
-   Inspected Docker Compose configuration and multi-container services.

### 3. Docker Storage

-   Observed data stored in a container's writable layer.
-   Created and used a Docker named volume for persistent data.
-   Mounted a host directory into a container using a bind mount.

### 4. Docker Networking

-   Created and inspected a custom Docker network.
-   Connected containers to the network.
-   Tested communication between containers using container names.
-   Verified access to the sample web server from a client container.

### 5. Kubernetes Deployment and Service

-   Checked the Kubernetes cluster node status.
-   Created an NGINX Deployment using a Kubernetes YAML manifest.
-   Created a NodePort Service to expose the application.
-   Verified Pods, Services, and endpoints.
-   Accessed the NGINX page using kubectl port-forward.

### 6. Kubernetes Deployment Strategies

-   Scaled the NGINX Deployment to multiple replicas.
-   Performed a rolling image update.
-   Checked rollout status.
-   Practised rolling back to the previous Deployment revision.
-   Verified the resulting Pods and Deployment image.

### 7. Containerization and Orchestration Report

-   Recorded the environment, architecture, manifests, deployment
    process, scaling results, rollback, and observations.
-   Included command output and practical screenshots as evidence.

### 8. Continuous Deployment with Jenkins

-   Created a Jenkins Pipeline named `kubernetes-continuous-deployment`.
-   Configured the pipeline to use the local Docker Desktop Kubernetes
    cluster.
-   Automated application of the Kubernetes Deployment and Service
    manifests.
-   Verified the rollout, Pods, and Service from the pipeline.
-   Confirmed a successful Jenkins build.

## Kubernetes Manifests

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `deployment.yaml`                   Defines the NGINX Deployment, Pod
                                      template, container image, and
                                      container port

  `service.yaml`                      Defines the NodePort Service that
                                      selects the NGINX Pods and exposes
                                      port 80
  -----------------------------------------------------------------------

Apply the manifests:

``` powershell
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Useful verification commands:

``` powershell
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get endpoints nginx-demo-service
kubectl rollout status deployment/nginx-demo
```

## Docker Commands Practised

``` powershell
# Build an image
docker build -t flask-docker-app:1.0 .

# Run a container
docker run -d --name flask-container -p 5000:5000 flask-docker-app:1.0

# List containers
docker ps
docker ps -a

# Stop, start, and remove a container
docker stop flask-container
docker start flask-container
docker rm flask-container

# List images
docker images

# Push an image (replace placeholders with your own values)
docker push <dockerhub-username>/<image-name>:<tag>

# Inspect Docker Compose configuration
docker compose config

# Create and list a named volume
docker volume create app-data
docker volume ls

# List Docker networks
docker network ls
```

## Jenkins Continuous Deployment Pipeline

The Jenkins pipeline contains stages to:

1.  Verify access to the Kubernetes cluster.
2.  Apply `deployment.yaml`.
3.  Apply `service.yaml`.
4.  Wait for the NGINX Deployment rollout.
5.  Verify the running Pods.
6.  Verify the NodePort Service.

The pipeline uses the local `kubectl.exe` executable and the Windows
Kubernetes configuration. The successful pipeline execution and console
output are documented in the practical evidence.

## Suggested Repository Structure

``` text
docker-kubernetes-practicals/
├── docker/
│   ├── task-1-containerization/
│   ├── task-2-containers-images-compose/
│   ├── task-3-storage/
│   └── task-4-networking/
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
├── jenkins/
│   └── Jenkinsfile
├── reports/
│   └── practical-reports-and-screenshots/
└── README.md
```

This is a suggested organization. Keep only folders and files that are
actually present in your repository.

## Learning Outcomes

-   Understood the Docker image and container lifecycle.
-   Practised data persistence with named volumes and bind mounts.
-   Learned how containers communicate over a Docker network.
-   Deployed and exposed an application using Kubernetes Deployment and
    Service resources.
-   Practised scaling, rolling updates, and rollbacks.
-   Used Jenkins to automate Kubernetes manifest application and
    deployment verification.

## Notes

-   Kubernetes practicals were performed on Docker Desktop Kubernetes on
    Windows.
-   The sample Kubernetes application was NGINX.
-   The sample Dockerized application was built with Python and Flask.
-   Update paths, image names, Docker Hub references, and filenames if
    your repository uses different values.
