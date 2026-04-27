## Lab 13 — Kubernetes with k3s

### Overview
In Lab 12, this application was containerized using Docker Compose 
running on a single VM. While Docker Compose is effective for local 
development, it lacks the ability to automatically recover from 
failures. Lab 13 migrates the same three-tier application (Apache, 
Flask, MariaDB) into a k3s Kubernetes cluster, introducing desired 
state management and self-healing capabilities.

### What Changed
Instead of defining services in a docker-compose.yml, each component 
is now declared as a Kubernetes Deployment with a corresponding 
Service. Credentials are managed through a Kubernetes Secret instead 
of a .env file. Database storage is handled by a PersistentVolumeClaim 
to ensure data survives pod restarts.

### Prerequisites
- k3s installed and running
- kubectl configured
- Images pushed to Docker Hub (docker-username/flask-app, docker-username/apache-web)
- Namespace and secret created (see create-secret.sh)

### Deploy
```bash
kubectl apply -f k8s/
```

### Verify
```bash
kubectl get pods -n ticket-app
curl http://localhost:30080/health
```

### Access
Navigate to `http://<VM-IP>:30080` in your browser to view the 
ticket dashboard.