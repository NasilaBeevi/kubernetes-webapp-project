
# Kubernetes Web Application Deployment

## Project Overview

This project demonstrates deploying a web application
on Kubernetes using AWS Ubuntu EC2, Docker and Minikube.

## Technologies Used

- AWS EC2
- Ubuntu 24.04
- Docker
- Kubernetes
- Minikube
- kubectl
- Nginx
- YAML
- Git and GitHub

## Architecture

Windows Laptop
      |
      | SSH
      |
AWS Ubuntu EC2
      |
Docker Engine
      |
Minikube Kubernetes Cluster
      |
Kubernetes Deployment
      |
3 Nginx Pods
      |
Kubernetes NodePort Service
      |
Web Application

## Features

- Kubernetes Deployment
- Three application replicas
- Kubernetes Service
- ConfigMap configuration
- Application scaling
- Pod self-healing
- Container logs and troubleshooting
- Rolling updates and rollback

## Deployment Commands

Apply ConfigMap:

kubectl apply -f kubernetes/configmap.yaml

Deploy application:

kubectl apply -f kubernetes/deployment.yaml

Create Service:

kubectl apply -f kubernetes/service.yaml

Check Pods:

kubectl get pods

Check Services:

kubectl get services

Scale application:

kubectl scale deployment kubernetes-webapp --replicas=5

## Access Application

Use kubectl port-forward:

kubectl port-forward --address 0.0.0.0 service/kubernetes-webapp-service 30080:80

Open:

http://EC2-PUBLIC-IP:30080

## Author

Nasila Beevi Anchudikkal
