* https://kubernetes.io/docs/tasks/tools/install-kubectl/
* https://www.digitalocean.com/docs/kubernetes/how-to/connect-with-kubectl/

On Windows, install the command line tools.
```
choco install kubernetes-cli
```

Test if it's working.
```
kubectl --kubeconfig="cluster1-kubeconfig-dupe.yaml" get nodes
```