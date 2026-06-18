# Student Echo Server Kubernetes Example

This is a plain Kubernetes manifest example for teaching core Kubernetes objects
before introducing Kustomize.

It uses the public Docker image:

```text
ealen/echo-server:latest
```

## Files

```text
01-namespace.yaml   # Creates a separate namespace
02-configmap.yaml   # Stores non-sensitive configuration
03-secret.yaml      # Stores sensitive configuration
04-deployment.yaml  # Runs the echo-server pods
05-service.yaml     # Gives pods a stable internal address
06-ingress.yaml     # Exposes the app through a hostname
```

## Apply

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-configmap.yaml
kubectl apply -f 03-secret.yaml
kubectl apply -f 04-deployment.yaml
kubectl apply -f 05-service.yaml
kubectl apply -f 06-ingress.yaml
```

Or apply everything:

```bash
kubectl apply -f .
```

## Check

```bash
kubectl -n student-demo get all
kubectl -n student-demo get configmap
kubectl -n student-demo get secret
kubectl -n student-demo get ingress
```

## Test

Add this to your local hosts file if your ingress controller uses localhost:

```text
127.0.0.1 mycluster.local.com
```

Then open:

```text
http://mycluster.local.com
```
