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

https://google.qwiklabs.com/focuses/15706?parent=catalog - GKE Workload optimization

- Configure **container-native** load balancing for load balancing through `ingress` for more efficient routing to pods
- Configure liveness probe to define meaningful conditions for automatic pod reboots.
- Configure a Pod disruption budget for ensuring application availability