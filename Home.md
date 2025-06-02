# Architecture Diagram :

![image](https://github.com/user-attachments/assets/93923ab6-9f61-4be4-b56e-111ec43734b7)

# Steps to Deploy Vikunja with Helm on Local Minikube
Prerequisites: Make sure the following are installed on your local machine:
* Minikube
* kubectl
* Helm

## Verify the installations:

`minikube version`

`kubectl version --client`

`helm version`

## Start Minikube Cluster

`minikube start`

## Enable Ingress Addon in Minikube

`minikube addons enable ingress`

## Clone the Helm Chart Repository

`git clone https://github.com/raheegit/vikunjaapp.git`

## Customize values.yaml
If needed, edit values.yaml to customize deployment parameters like replica count or resource limits.

## Install Helm Dependencies
Ensure subcharts (vikunja and postgresql) are pulled:

`helm dependency update`

## Deploy the Umbrella Chart
Install the Helm chart to deploy both PostgreSQL and Vikunja app:

`helm install vikunjaapp ./ -n vikunja --create-namespace`

## Verify the Deployment
`kubectl get pods -n vikunja`
Expected pods:
* postgresql-... (2 replicas)
* vikunja-... (Vikunja app)

## Check services:
`kubectl get svc -n vikunja`

## Expose Vikunja App URL via Minikube Service

`minikube service vikunja --url -n vikunja`

## Check NGINX Ingress Pod Status & IP

`kubectl get pods -n ingress-nginx -o wide`

##  Port Forward Ingress Controller 
`kubectl -n ingress-nginx port-forward pod/ingress-nginx-controller-<pod-name> \
  --address 0.0.0.0 80:80 443:443`

## You forward Ingress controller’s port (80) so your browser can access it at:

`http://vikunja.local`

