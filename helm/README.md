# Helm Deployment Guide

This directory contains the Helm chart used to deploy the **Goal
Setter** application on Kubernetes.

The application consists of:

-   React frontend
-   Node.js backend
-   MongoDB database

The Helm chart packages the Kubernetes resources required by the
application and provides a reusable way to install, upgrade, and remove
the deployment.

------------------------------------------------------------------------

## Prerequisites

A Kubernetes cluster must already be running before installing the
application.

The following cluster-level components must be installed separately:

1.  **Ingress Controller** -- required to process the application's
    Ingress resource.
2.  **Metrics Server** -- required by the Horizontal Pod Autoscaler
    (HPA).
3.  **Dynamic Storage Provisioner** -- required to dynamically provision
    PersistentVolumes for MongoDB PVCs.

> **Important:** These components are cluster dependencies. They are not
> installed or managed by this Helm chart.

------------------------------------------------------------------------

## 1. Install an Ingress Controller

The application uses a Kubernetes `Ingress` resource to expose the
frontend.

For a local Kubernetes environment, install an Ingress Controller
appropriate for your cluster.

For example, with ingress-nginx:

``` bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace
```

Verify that the controller is running:

``` bash
kubectl get pods -n ingress-nginx
```

The Ingress Controller must be running before installing the application
chart.

------------------------------------------------------------------------

## 2. Install Metrics Server

The backend uses a **Horizontal Pod Autoscaler**.

Metrics Server provides the CPU and memory metrics required by the HPA.

Install Metrics Server:

``` bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Verify the installation:

``` bash
kubectl get pods -n kube-system
```

Check whether metrics are available:

``` bash
kubectl top nodes
kubectl top pods
```

If CPU and memory usage are returned, Metrics Server is working
correctly.

------------------------------------------------------------------------

## 3. Install a Dynamic Storage Provisioner

MongoDB uses `PersistentVolumeClaims` for persistent storage.

A dynamic storage provisioner is required so Kubernetes can
automatically create PersistentVolumes when MongoDB requests storage
through a PVC.

For a local Kubernetes cluster, `local-path-provisioner` can be used.

Install it with:

``` bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
```

Verify the provisioner:

``` bash
kubectl get pods -n local-path-storage
```

Check the available StorageClasses:

``` bash
kubectl get storageclass
```

You should see a `local-path` StorageClass.

> **Note:** `local-path-provisioner` is intended for local Kubernetes
> environments. Cloud Kubernetes environments should normally use the
> storage provisioner appropriate for the cloud platform.

------------------------------------------------------------------------

## 4. Generate the MongoDB Keyfile

MongoDB is configured as a replica set.

The MongoDB members use a keyfile for **internal authentication** with
each other.

Generate the keyfile:

``` bash
openssl rand -base64 756 > mongo-keyfile
```

Set the required permissions:

``` bash
chmod 400 mongo-keyfile
```

The keyfile is sensitive and must not be committed to Git.

------------------------------------------------------------------------

## 5. Place the Keyfile in the Helm Chart

The Helm chart expects the MongoDB keyfile inside its `files` directory.

The structure should be:

``` text
helm/
└── goal-setter-app/
    ├── Chart.yaml
    ├── values.yaml
    ├── files/
    │   └── mongo-keyfile
    └── templates/
        ├── ...
```

Copy the generated `mongo-keyfile` into:

``` text
helm/goal-setter-app/files/mongo-keyfile
```

The chart reads this file during rendering and uses it to create the
Kubernetes Secret required for MongoDB internal authentication.

Add the keyfile to `.gitignore`:

``` gitignore
files/mongo-keyfile
```

> **Important:** Do not push `mongo-keyfile` to the repository.

------------------------------------------------------------------------

## 6. Install the Helm Chart

Navigate to the Helm chart directory:

``` bash
cd helm/goal-setter-app
```

Before installing, validate the chart:

``` bash
helm lint .
```

You can also preview the generated Kubernetes manifests:

``` bash
helm template goal-setter-app .
```

If everything looks correct, install the application:

``` bash
helm install goal-setter-app .
```

Helm will create the application resources defined in the chart.

These include:

-   Frontend Deployment
-   Frontend Service
-   Backend Deployment
-   Backend Service
-   MongoDB StatefulSet
-   MongoDB Headless Service
-   PersistentVolumeClaims
-   ConfigMaps
-   Secrets
-   Horizontal Pod Autoscaler
-   Ingress

**Note** - HPA is not yet implemented

------------------------------------------------------------------------

## 7. Verify the Deployment

Check the Helm release:

``` bash
helm list
```

Check the Pods:

``` bash
kubectl get pods
```

Check Deployments:

``` bash
kubectl get deployments
```

Check the MongoDB StatefulSet:

``` bash
kubectl get statefulsets
```

Check Services:

``` bash
kubectl get services
```

Check PersistentVolumeClaims:

``` bash
kubectl get pvc
```

Check the HPA:

``` bash
kubectl get hpa
```

Check the Ingress:

``` bash
kubectl get ingress
```

All application Pods should reach the `Running` state, and MongoDB PVCs
should eventually reach the `Bound` state.

------------------------------------------------------------------------

## 8. Verify MongoDB Storage

MongoDB is deployed as a StatefulSet and uses persistent storage.

Check the PVCs:

``` bash
kubectl get pvc
```

Check the dynamically provisioned PersistentVolumes:

``` bash
kubectl get pv
```

The PVCs should show:

``` text
STATUS
Bound
```

This confirms that the storage provisioner successfully created and
bound the required PersistentVolumes.

------------------------------------------------------------------------

## 9. Verify the Horizontal Pod Autoscaler

Check the HPA:

``` bash
kubectl get hpa
```

You can also check the resource metrics directly:

``` bash
kubectl top pods
```

The HPA uses the metrics provided by Metrics Server to determine whether
the backend needs additional replicas.

------------------------------------------------------------------------

## 10. Access the Application

Check the Ingress:

``` bash
kubectl get ingress
```

The application can be accessed using the address exposed by the Ingress
Controller.

The exact address depends on the Kubernetes environment and its
networking configuration.

------------------------------------------------------------------------

## Helm Operations

### Upgrade

After making changes to the Helm chart or values:

``` bash
helm upgrade goal-setter-app .
```

### Check Release Status

``` bash
helm status goal-setter-app
```

### View Rendered Resources

``` bash
helm get manifest goal-setter-app
```

### View Helm Values

``` bash
helm get values goal-setter-app
```

### Uninstall

``` bash
helm uninstall goal-setter-app
```

> **Note:** Removing the Helm release removes the resources managed by
> Helm. The final behavior of persistent storage depends on the
> PersistentVolume and StorageClass reclaim policies configured in the
> cluster.

------------------------------------------------------------------------

## Deployment Flow

``` text
                Kubernetes Cluster
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
 Ingress Controller  Metrics Server  Storage Provisioner
        |              |              |
        +--------------+--------------+
                       |
                       v
                  Helm Chart
                       |
                 helm install
                       |
                       v
             Goal Setter Application
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
    Frontend        Backend        MongoDB
                                      |
                                      v
                                     PVC
                                      |
                                      v
                                     PV
```

------------------------------------------------------------------------

## What Helm Manages

The cluster-level dependencies are installed separately:

``` text
Ingress Controller
Metrics Server
Storage Provisioner
```

Once these prerequisites are available, Helm manages the application
deployment:

``` text
                     Helm Chart
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
    Frontend          Backend          MongoDB
    Deployment       Deployment       StatefulSet
        |                |                |
        v                v                v
     Service          Service        Headless Service
                                         |
                                         v
                                        PVC
        +--------------------------------+
        |
        v
 ConfigMaps / Secrets / HPA / Ingress
```

This keeps the Helm chart focused on the application while cluster-wide
dependencies remain independent.

------------------------------------------------------------------------

## Installation Summary

The complete installation process is:

``` text
1. Start / create Kubernetes cluster
                  |
                  v
2. Install Ingress Controller
                  |
                  v
3. Install Metrics Server
                  |
                  v
4. Install Dynamic Storage Provisioner
                  |
                  v
5. Generate MongoDB keyfile
                  |
                  v
6. Place keyfile in helm/goal-setter-app/files/
                  |
                  v
7. Run helm lint
                  |
                  v
8. Run helm install
                  |
                  v
9. Verify Pods, Services, PVCs, HPA and Ingress
                  |
                  v
10. Access the application
```

Once the prerequisites are installed and the MongoDB keyfile is
available, **Helm handles the rest of the application deployment**.
