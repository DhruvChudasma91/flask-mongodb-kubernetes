# Flask + MongoDB Application on Kubernetes

![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-blue)
![Flask](https://img.shields.io/badge/Flask-Python-green)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-brightgreen)
![Minikube](https://img.shields.io/badge/Minikube-Local%20K8s-orange)

## Table of Contents
- Project Overview
- Dockerfile for the Flask Application
- Build and Push Docker Image
- Kubernetes YAML Files
- Deployment Steps on Minikube
- DNS Resolution in Kubernetes
- Resource Requests and Limits
- Autoscaling (HPA) and Testing Scenarios
- Design Choices and Alternatives
- Conclusion


## Project Overview

This project demonstrates the deployment of a Python Flask application that interacts with a MongoDB database on a Kubernetes cluster using Minikube. The application exposes REST endpoints to insert and retrieve data, while MongoDB is configured with authentication and persistent storage to ensure data durability.

The Flask application is containerized using Docker and deployed with multiple replicas for high availability. Kubernetes Services enable internal and external communication, while a Horizontal Pod Autoscaler (HPA) dynamically scales the Flask application based on CPU utilization. The setup follows Kubernetes best practices, including the use of Secrets, Persistent Volumes, and DNS-based service discovery.

## Dockerfile for the Flask Application

The Flask application is containerized using a Dockerfile located at the root of the project. The Dockerfile uses a lightweight official Python base image and installs all required dependencies defined in `requirements.txt`.

The container exposes port `5000`, which is used by the Flask application. Environment variables are configured to define the Flask entry point, and the application is started using `flask run` with the host set to `0.0.0.0` to allow access from outside the container. This Dockerfile ensures the application is portable and can be deployed consistently across environments.

## Build and Push Docker Image

Follow the steps below to build and push the Flask application Docker image to a container registry (Docker Hub).

### Step 1: Login to Docker Hub
```bash
docker login
```
### Step 2: Build the Docker Image
```bash
docker build -t dhruv9193/flask-mongodb-app:2.0 .
```
### Step 3: Verify the Image Locally
```bash
docker images
```
### Step 4: Push the Image to Docker Hub
```bash
docker push dhruv9193/flask-mongodb-app:2.0
```

## Kubernetes YAML Files

All Kubernetes resource definitions are stored in the `k8s/` directory. Below is a list of the YAML files created and their purposes.

### MongoDB Resources
- **mongo-secret.yaml**  
  Stores MongoDB authentication credentials (username and password) using Kubernetes Secrets.

- **mongo-pv.yaml**  
  Defines a Persistent Volume (PV) to provide durable storage for MongoDB data.

- **mongo-pvc.yaml**  
  Defines a Persistent Volume Claim (PVC) that requests storage from the Persistent Volume for MongoDB.

- **mongo-statefulset.yaml**  
  Deploys MongoDB as a StatefulSet with authentication enabled and persistent storage mounted at `/data/db`.

- **mongo-service.yaml**  
  Creates an internal headless Service to expose MongoDB within the Kubernetes cluster using DNS-based discovery.

### Flask Application Resources
- **flask-deployment.yaml**  
  Deploys the Flask application with multiple replicas, resource requests and limits, and environment variables for MongoDB connectivity.

- **flask-service.yaml**  
  Exposes the Flask application using a NodePort Service, allowing access from the local machine when running on Minikube.

- **flask-hpa.yaml**  
  Configures a Horizontal Pod Autoscaler (HPA) to automatically scale Flask pods based on CPU utilization.

## Deployment Steps on Minikube

Follow the steps below to deploy the Flask application and MongoDB on a Minikube Kubernetes cluster.

### Prerequisites
Ensure the following tools are installed on your local system:
- Docker
- Minikube
- kubectl

### Step 1: Start Minikube
```bash
minikube start --driver=docker
```
### Step 2: Deploy MongoDB Resources
Apply the MongoDB-related Kubernetes resources in the following order:
```bash
kubectl apply -f k8s/mongo-secret.yaml
kubectl apply -f k8s/mongo-pv.yaml
kubectl apply -f k8s/mongo-pvc.yaml
kubectl apply -f k8s/mongo-service.yaml
kubectl apply -f k8s/mongo-statefulset.yaml
```
Verify MongoDB is running:
```bash
kubectl get pods
kubectl get pvc
```
### Step 3: Deploy Flask Application
Apply the Flask Deployment and Service:
```bash
kubectl apply -f k8s/flask-deployment.yaml
kubectl apply -f k8s/flask-service.yaml
```
Verify Flask pods:
```bash
kubectl get pods
```
### Step 4: Access the Flask Application
Expose the Flask service using Minikube:
```bash
minikube service flask-service
```

## DNS Resolution in Kubernetes

Kubernetes uses an internal DNS service to enable communication between pods using service names instead of IP addresses. When a Service is created in a Kubernetes cluster, it is automatically assigned a DNS name that can be used by other pods to reach it.

In this project, MongoDB is exposed inside the cluster using a Kubernetes Service named `mongo`. The Flask application connects to MongoDB by using this service name as the hostname. When the Flask pod attempts to connect, Kubernetes DNS resolves the service name `mongo` to the IP address of the MongoDB pod.

This DNS-based communication allows reliable inter-pod connectivity because pod IP addresses are dynamic and may change during restarts or rescheduling. Using service names ensures that the application remains stable, scalable, and decoupled from underlying infrastructure changes.

## Resource Requests and Limits

In Kubernetes, resource requests and limits are used to manage CPU and memory consumption of containers. A resource request defines the minimum amount of CPU and memory that a container is guaranteed, while a resource limit defines the maximum amount of resources the container is allowed to use.

In this project, resource requests and limits are configured for the Flask application to ensure predictable performance and fair resource allocation within the cluster. The Flask container requests `0.2 CPU` and `250Mi` of memory, ensuring sufficient resources for normal operation. The resource limits are set to `0.5 CPU` and `500Mi` of memory to prevent a single container from consuming excessive resources.

These configurations are essential for enabling Horizontal Pod Autoscaling (HPA), as Kubernetes uses the requested CPU values to calculate utilization percentages. Properly defining requests and limits helps maintain cluster stability and supports efficient scaling behavior.

## Autoscaling (HPA) and Testing Scenarios

Horizontal Pod Autoscaling (HPA) was implemented for the Flask application to automatically scale pods based on CPU utilization. The HPA was configured with a minimum of 2 replicas and a maximum of 5 replicas, with a CPU utilization threshold of 70%.

### Autoscaling Configuration
- **Target:** Flask Deployment
- **Metric:** CPU utilization
- **Threshold:** 70%
- **Minimum replicas:** 2
- **Maximum replicas:** 5

### Load Testing Method
To test autoscaling behavior, a temporary load generator pod was created using the BusyBox image. Continuous HTTP requests were sent to the Flask service using a loop that repeatedly accessed the application endpoint. This artificial load increased CPU usage on the Flask pods.

### Observed Results
- Initially, the Flask application was running with 2 replicas.
- As CPU utilization increased and approached the 70% threshold, the HPA automatically scaled the application up to 3 replicas.
- After stopping the load generator, CPU utilization dropped, and the HPA scaled the application back down to the minimum of 2 replicas.

### Issues Encountered
Initially, CPU metrics were unavailable because the Kubernetes metrics-server was not enabled in Minikube. After enabling the metrics-server and allowing time for initialization, metrics became available and autoscaling functioned as expected.

### Screenshots
The following screenshots demonstrate autoscaling behavior during testing:
- HPA status showing increased CPU utilization and replica count
- Flask pods scaling up during load
- Flask pods scaling down after load removal

Screenshots are available in the `screenshots/` directory:
- `screenshots/hpa-scale-up.png`
- `screenshots/pods-scaled-up.png`
- `screenshots/pods-scaled-down.png`

### Autoscaling Screenshots

**HPA Scaling Up (CPU threshold crossed):**

![HPA Scale Up](screenshots/hpa-scale-up.png)

**Flask Pods Scaled Up During Load:**

![Pods Scaled Up](screenshots/pods-scaled-up.png)

**Flask Pods Scaled Down After Load Removal:**

![Pods Scaled Down](screenshots/pods-scaled-down.png)

## Design Choices and Alternatives

Several design decisions were made to ensure the application follows Kubernetes best practices while remaining suitable for a local Minikube environment.

### MongoDB as a StatefulSet
MongoDB was deployed using a StatefulSet to provide stable network identities and persistent storage. Databases require consistent storage and predictable pod behavior, which StatefulSets are designed to handle. A standard Deployment was not chosen because it does not guarantee stable identities or storage persistence.

### Use of Kubernetes Secrets
MongoDB credentials were stored using Kubernetes Secrets to avoid hardcoding sensitive information in application code or configuration files. This approach improves security and allows credentials to be managed independently. An alternative approach of embedding credentials directly in environment variables or source code was avoided due to security risks.

### Persistent Volumes with hostPath
Persistent Volumes and Persistent Volume Claims were used to ensure MongoDB data persists across pod restarts. The `hostPath` volume type was chosen because the deployment targets Minikube, which runs on a local machine. In a production environment, cloud-managed storage solutions such as AWS EBS or GCP Persistent Disks would be preferred.

### NodePort Service for Flask Application
The Flask application was exposed using a NodePort service to allow access from the local machine when running on Minikube. An Ingress controller was not used to keep the setup simple and focused on core Kubernetes concepts.

### Horizontal Pod Autoscaler Based on CPU Utilization
CPU-based autoscaling was implemented using a Horizontal Pod Autoscaler to dynamically scale Flask pods under load. CPU utilization was chosen as it is a common and easily measurable metric. Autoscaling based on custom or memory metrics was considered but not implemented to keep the setup simple.

### Minikube for Local Kubernetes Cluster
Minikube was used to run the Kubernetes cluster locally, as it provides an easy and lightweight way to test Kubernetes deployments without requiring cloud infrastructure. Managed Kubernetes services were not used because the assignment focuses on local deployment and understanding Kubernetes fundamentals.

## Conclusion

This project successfully demonstrates the deployment of a Python Flask application with a MongoDB backend on a Kubernetes cluster using Minikube. The application was containerized using Docker, deployed with multiple replicas, and configured with persistent storage, authentication, and secure credential management.

Key Kubernetes concepts such as Services, DNS-based inter-pod communication, resource requests and limits, and Horizontal Pod Autoscaling were implemented and tested. Autoscaling behavior was validated under load, and scaling decisions were documented with results and screenshots.

Overall, this setup follows Kubernetes best practices and fulfills all the requirements outlined in the assignment, providing a scalable, secure, and production-oriented deployment approach.
