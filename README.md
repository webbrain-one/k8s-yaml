

# k8s-yaml

This repository contains Kubernetes YAML manifests for deploying a Redis instance.

## Usage
Apply the configuration with:
```bash
kubectl apply -f redis/redis.yaml
```
The service exposes Redis on port `30000` via a `NodePort`.
