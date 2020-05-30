## Verify roles and permissions
API servers create a set of default ClusterRole and ClusterRoleBinding objects. Many of these are `system:` prefixed, which indicates that the resource is directly managed by the cluster control plane. All of the default ClusterRoles and ClusterRoleBindings are labeled with `kubernetes.io/bootstrapping=rbac-defaults`.

```
kubectl get clusterroles

NAME                                                                   CREATED AT
admin                                                                  2020-05-27T07:32:16Z
cluster-admin                                                          2020-05-27T07:32:16Z
coredns                                                                2020-05-27T07:31:51Z
edit                                                                   2020-05-27T07:32:16Z
kubernetes-dashboard                                                   2020-05-27T07:31:50Z
microk8s-hostpath                                                      2020-05-27T07:32:17Z
system:aggregate-to-admin                                              2020-05-27T07:32:16Z
system:aggregate-to-edit                                               2020-05-27T07:32:16Z
system:aggregate-to-view                                               2020-05-27T07:32:16Z
system:auth-delegator                                                  2020-05-27T07:32:16Z
system:basic-user                                                      2020-05-27T07:32:16Z

microk8s config

```
## Admin password
```
microk8s config | grep password | awk '{print $2}'
NG5aM0czUnFTRGtPZVNMdldPUGRYRWVKb3lkMktXNm9uK1dHYUs5RW9mTT0K
```

## Admin token
```
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep kubeadmin | awk '{print $1}') | grep token: | awk '{print $2}'

```