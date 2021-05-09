Running commands inside the pod

```sh
kubectl exec pod-name -- touch /tmp/alive

# Example
# kubectl exec readiness-a54sfa-pod -- touch /tmp/healthz
```
