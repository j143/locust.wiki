Running commands inside the pod

```sh
kubectl exec pod-name -- touch /tmp/alive

# Example
# kubectl exec readiness-a54sfa-pod -- touch /tmp/healthz
```

for loop in sh

```sh
for node in $(kubectl get nodes -l cloud.google.com/gke-nodepool=default-pool -o=name); do
  kubectl uncordon "$node";
done
```