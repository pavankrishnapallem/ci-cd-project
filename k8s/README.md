# Kubernetes Deployment

This directory contains the Kubernetes configuration used to deploy the multi-tier application.

The application consists of:

* React frontend
* Node.js backend
* MongoDB database

The Kubernetes deployment provides service discovery, persistent storage, configuration management, health checks, and horizontal scaling.

## Architecture


The application follows a multi-tier architecture deployed on Kubernetes.

<p align="center">
  <img src="./architecture.png" alt="Kubernetes Architecture" width="800">
</p>

## Kubernetes Resources

The application uses the following Kubernetes resources.

### Deployments

Separate Deployments are used for the frontend and backend.

**Frontend Deployment**

* Runs multiple frontend replicas.
* Provides declarative management of frontend Pods.
* Supports rolling updates and self-healing.

**Backend Deployment**

* Runs multiple backend replicas.
* Provides declarative management of backend Pods.
* Can be scaled horizontally using HPA.

### Services

Kubernetes Services provide stable networking between application components.

The main services are:

* **Frontend Service** — exposes the frontend Pods.
* **Backend Service** — provides an internal endpoint for communication with the backend.
* **MongoDB Headless Service** — provides stable DNS identities required by the MongoDB StatefulSet and replica set.

The backend communicates with MongoDB through the MongoDB Service rather than directly addressing individual Pods.

### StatefulSet

MongoDB is deployed using a StatefulSet instead of a Deployment.

A StatefulSet provides:

* Stable Pod identities
* Stable network identities
* Ordered Pod management
* Persistent storage association

This is important for MongoDB replica-set configuration because MongoDB members need stable hostnames.

### PersistentVolumeClaim

MongoDB uses a PersistentVolumeClaim to provide persistent storage.

The PVC ensures that MongoDB data is stored outside the temporary lifecycle of a container.

If a MongoDB Pod is recreated, its persistent data can be retained through the associated persistent storage.

These PV's are created using dynamic provisioning with a suitable storage class, for this project we used local-path-provisioner with mongo-storage-class.

Note: local-path-provisioner needs to installed for this to work

This project is implemented on a kind cluster, the cluster config is provided in kind-config.yaml, the PV's we use are host path PV's, these are mounted onto containers in two levels - 

Level-1: Host system directory is mounted to kind-node using kind-config.

Level-2: node's directory is mounted onto containers in the pods.

In this way we acheive persistence.

## Configuration

### ConfigMap

Non-sensitive application configuration is stored in a ConfigMap.

This keeps configuration separate from the container image and allows the application configuration to be changed without rebuilding the image.

### Secret

Sensitive information is stored using Kubernetes Secrets.

Secrets are used for values such as:

* MongoDB authentication information
* MongoDB replica-set keyfile

The MongoDB keyfile is mounted into the Pod through a Secret volume and copied into the appropriate location using an init container.

Note: mongo-keyfile secret is not provided, it has to created by the user. Though all the configuration is already defined in helm, where all you have to do is generate the key 

## MongoDB Replica Set

MongoDB is configured as a replica set.

The StatefulSet provides stable Pod names and the headless Service provides stable DNS names.

For example:

```text
mongodb-0.<headless-service>.<namespace>.svc.cluster.local
```

This allows MongoDB members to identify each other using stable network identities.

The MongoDB keyfile is used for internal authentication between replica-set members.

Note: Install project using helm, as there is an initialization job for replicaset in helm, you need to initialize replicaset manually if you use kubernetes manifests.

## Init Container

An init container prepares the MongoDB keyfile before the main MongoDB container starts.

The Secret is mounted into the Pod as a read-only volume. The init container copies the keyfile into an `emptyDir` volume with the required permissions.

The MongoDB container then mounts this prepared volume.

This separates the Kubernetes Secret mount from the location and permissions required by MongoDB.

## Horizontal Pod Autoscaling

Prerequisities: Metrics server needs to be installed and configured properly for HPA to function.

Horizontal Pod Autoscaling is configured for the backend.

The HPA can automatically increase or decrease the number of backend replicas based on resource utilization.

```text
                    ┌──────────────┐
                    │     HPA      │
                    └──────┬───────┘
                           │
                 scales backend replicas
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Backend-1    Backend-2    Backend-3
```

This allows the backend to handle increased workload without manually changing the replica count.

## Health Checks

Readiness and liveness probes are used to monitor application health.

### Liveness Probe

The liveness probe determines whether a container is still functioning correctly.

If the container becomes unhealthy, Kubernetes can restart it.

### Readiness Probe

The readiness probe determines whether a Pod is ready to receive traffic.

A Pod that fails its readiness probe is removed from the Service endpoints until it becomes ready again.

This prevents traffic from being sent to an application that is not ready.

## Resource Management

CPU and memory requests/limits are defined for application containers.

**Requests** specify the resources required by a container and are used by Kubernetes during scheduling.

**Limits** define the maximum resources a container can consume.

Resource configuration also provides the metrics required for CPU-based HPA operation.

## Self-Healing

Kubernetes continuously compares the desired state with the current state.

For example, if a frontend Deployment specifies:

```yaml
replicas: 2
```

and one Pod fails, Kubernetes creates another Pod to maintain the desired number of replicas.

This provides automatic recovery from Pod failures.

## Rolling Updates

Deployments support rolling updates when a new container image is deployed.

Instead of stopping all existing Pods at once, Kubernetes gradually replaces old Pods with new ones.

This helps reduce application downtime during deployments.

## Deployment Using kubectl

The Kubernetes manifests can be applied using:

```bash
kubectl apply -f .
```

Check the resources:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get statefulsets
kubectl get pvc
```

Check the HPA:

```bash
kubectl get hpa
```

Inspect a resource:

```bash
kubectl describe pod <pod-name>
```

View application logs:

```bash
kubectl logs <pod-name>
```

## Verify Application

Check the status of the deployed Pods:

```bash
kubectl get pods
```

Check Services:

```bash
kubectl get svc
```

Check the Ingress:

```bash
kubectl get ingress
```

The application can then be accessed through the configured Ingress endpoint.

## Kubernetes Concepts Demonstrated

This project demonstrates practical usage of:

* Pods
* Deployments
* StatefulSets
* Services
* Headless Services
* ConfigMaps
* Secrets
* Init Containers
* PersistentVolumeClaims
* Ingress
* Horizontal Pod Autoscaler
* Readiness probes
* Liveness probes
* Resource requests and limits
* Rolling updates
* Kubernetes service discovery
* Persistent storage
* MongoDB replica sets

## Project Structure

```text
kubernetes/
├── namespace.yaml
├── configmap.yaml
├── secret.yaml
├── frontend-deployment.yaml
├── frontend-service.yaml
├── backend-deployment.yaml
├── backend-service.yaml
├── mongo-statefulset.yaml
├── mongo-service.yaml
├── mongo-pvc.yaml
├── mongo-secret.yaml
├── hpa.yaml
└── ingress.yaml
```

> The exact filenames may differ depending on the final repository structure.

## Deployment Flow

```text
Kubernetes Manifests
        │
        ▼
   kubectl apply
        │
        ▼
   Kubernetes API
        │
        ├───────────────┐
        ▼               ▼
   Deployments      StatefulSet
        │               │
        ▼               ▼
   Frontend/Backend   MongoDB
        │               │
        │               ▼
        │              PVC
        │
        ▼
     Services
        │
        ▼
      Ingress
        │
        ▼
      Users
```

## Purpose of the Kubernetes Layer

The Kubernetes layer provides the runtime platform for the application.

It handles:

* Container orchestration
* Service discovery
* Application availability
* Pod recovery
* Persistent database storage
* Configuration management
* Secret management
* Health monitoring
* Horizontal scaling
* Rolling application updates

The Kubernetes configuration is intentionally kept separate from the Helm deployment. Helm is used as a packaging and templating layer on top of these Kubernetes resources and is documented separately.
