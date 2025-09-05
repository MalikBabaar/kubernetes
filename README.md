# Kubernetes NGINX Deployment

This repository contains Kubernetes manifests to deploy **NGINX** with a **NodePort** service.

## Files

- `nginx-deployment.yaml`: Deployment configuration for NGINX pods.
- `nginx-service.yaml`: Service configuration exposing NGINX via NodePort.

## Prerequisites

- A running Kubernetes cluster (e.g., Minikube, Docker Desktop Kubernetes, or a cloud provider).
- `kubectl` CLI configured to communicate with your cluster.

## How to Deploy

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/k8s-nginx.git
   cd k8s-nginx ```

2. Apply the deployments:

kubectl apply -f nginx-deployment.yaml

3. Apply the service:

kubectl apply -f nginx-service.yaml

4. Verify the pods are running:

kubectl get pods

5. Get node ip:

kubectl get nodes -o wide

6. Access NGINX in your browser or via curl:

http://<node-ip>:30080

