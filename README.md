# A3-Mega GKE Cluster NCCL Test

 1.) Execute cluster-toolkit deployment as shown: https://cloud.google.com/cluster-toolkit/docs/deploy/deploy-a3-mega-gke-cluster.

 2.) Clone this repo to local environment https://github.com/ericehanley/a3-mega-tcpxo-fix/tree/main. 

 3.) Deploy GPUDirect-TCPXO DaemonSet and verify running status. 
```
kubectl apply -f nccl-tcpxo-installer.yaml
kubectl get pods -n=kube-system -l=name=nccl-tcpxo-installer
```  
 4.) Deploy 2-node NCCL test pods with GPUDirect-TCPXO sidecar container and NCCL test script container:  
```
kubectl apply -f nccl-test-latest.yaml #deploy pods
kubectl exec --stdin --tty --container=nccl-test nccl-test-host-1 -- /scripts/allgather.sh nccl-host-1 nccl-host-2 # trigger all gather
```  

### Notes:
* For n-node test, copy and paste sections of nccl-test-latest.yaml accordingly, i.e. nccl-host-3, nccl-host-4 etc. **Four node test is provided for convenience.**
```
# four-node test example
kubectl apply -f nccl-test-latest-4-node.yaml
kubectl exec --stdin --tty --container=nccl-test nccl-test-host-1 -- /scripts/allgather.sh nccl-host-1 nccl-host-2 nccl-host-3 nccl-host-4
```
* For other workloads note NCCL configuration guidance: https://docs.cloud.google.com/kubernetes-engine/docs/how-to/gpu-bandwidth-gpudirect-tcpx#environment-variables-nccl
* Note required changes to manifests for GPUDirect use in Pods: https://docs.cloud.google.com/kubernetes-engine/docs/how-to/gpu-bandwidth-gpudirect-tcpx#add-gpudirect-manifests