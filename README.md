# Crossplane v2 connection details

> [!WARNING]
> This is a demo repo of raw files used to test Crossplane connection details and build out the XR connection details composition guide in https://docs.crossplane.io/latest/guides/connection-details-composition/
>
> This is not a comprehensive guide, it makes a lot of assumptions, and doesn't contain every step.
>
> Using the official Crossplane docs guide is recommended.

## Pre-reqs

Create a `kind` cluster and install latest stable Crossplane:
```
kind create cluster
```

```
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update

# v2
helm install crossplane --namespace crossplane-system --create-namespace crossplane-stable/crossplane --set args='{"--debug","--circuit-breaker-burst=500.0", "--circuit-breaker-refill-rate=5.0", "--circuit-breaker-cooldown=1m"}'

# v1
helm install crossplane --namespace crossplane-system --create-namespace crossplane-stable/crossplane --set args='{"--debug"}' --version 1.20.4
```

Install required funtions and providers:
```
kubectl apply -f extensions.yaml
```

Ensure that the providers and functions are installed:
```
kubectl get pkg
```

### Configure AWS Credentials
```
AWS_PROFILE=default && echo -e "[default]\naws_access_key_id = $(aws configure get aws_access_key_id --profile $AWS_PROFILE)\naws_secret_access_key = $(aws configure get aws_secret_access_key --profile $AWS_PROFILE)" > aws-credentials.txt
kubectl create secret generic aws-secret -n crossplane-system --from-file=creds=./aws-credentials.txt
kubectl apply -f providerconfig.yaml
```


## v2 examples

```
kubectl apply -f xrd.yaml
kubectl apply -f xrd-cluster.yaml
```

```
kubectl apply -f composition-go-templating.yaml
kubectl apply -f composition-python.yaml
kubectl apply -f composition-kcl.yaml
kubectl apply -f composition-p-and-t.yaml
kubectl apply -f composition-p-and-t-cluster.yaml
```

### Namespaced scoped XR

```
kubectl apply -f xr.yaml
```

```
crossplane beta trace useraccesskey.example.org/my-keys
```

### Cluster scoped XR

```
kubectl apply -f xr-cluster.yaml
```

```
crossplane beta trace clusteruseraccesskey.example.org/my-keys
```

### Verifying connection details

```
kubectl describe secret -l crossplane.io/composite=cool-user
Name:         cool-user-f5bdc3781010
Namespace:    default
Labels:       crossplane.io/composite=cool-user
Annotations:  crossplane.io/composition-resource-name: connection-secret

Type:  Opaque

Data
====
password-0:  40 bytes
password-1:  40 bytes
user-0:      20 bytes
user-1:      20 bytes
```

## v1 test - how did connection secrets work in v1?

```
kubectl create namespace xr-sec-ns
kubectl create namespace mr-sec-ns
```

```
kubectl apply -f v1/xrd.yaml
kubectl apply -f v1/composition.yaml
```

```
kubectl apply -f v1/claim.yaml
```

```
crossplane beta trace secrettest.example.org/test-secrets -s
```