# Create PVC

The original link [How to setup MicroK8s with RBAC and Storage](https://www.igy.cx/posts/setup-microk8s-rbac-storage/#create-a-persistent-volume)




## Create a StorageClass

The following file `tektoncd-storageclass.yml` file will create a storage class with name `tektoncd-class`, using the microk8s.io/hostpath storage provisioner.

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: tektoncd-class
provisioner: microk8s.io/hostpath
reclaimPolicy: Delete
volumeBindingMode: Immediate
```

```
$ kubectl apply -f tektoncd-storageclass.yml
storageclass.storage.k8s.io/tektoncd-class created
```
##Create a Persistent Volume Claim

This `tektoncd-persistent-volume-claim.yml` file creates a persistent volume claim named 'tektoncd-volume-claim'. This claim will request 5 gigabytes of storage space from the StorageClass named demo that we created in the previous step.

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name:  tektoncd-volume-claim
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: tektoncd-class
  resources:
    requests:
      storage: 5G
```

```
$ kubectl apply -f tektoncd-persistent-volume-claim.yml
persistentvolumeclaim/tektoncd-volume-claim created
```
##Access the Persistent Volume

This `demo-pod.yml` file creates a pod that runs the sleep command. The persistent-volume-claim `demo-volume-claim` provides a volume that is mounted at `/tmp/test`

```
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: demo
  name: demo
spec:
  volumes:
    - name: demo-storage
      persistentVolumeClaim:
        claimName: tektoncd-volume-claim
  containers:
  - args:
    - sleep
    - "3600"
    image: busybox
    name: demo
    volumeMounts:
      - mountPath: "/tmp/test"
        name: demo-storage
  dnsPolicy: ClusterFirst
  restartPolicy: Never

```
```
$ kubectl apply -f demo-pod.yml 
pod/demo created
```

# Verify the volume was mounted into the pod
```
$ kubectl exec demo -it -- df -h
Filesystem                Size      Used Available Use% Mounted on
overlay                 231.3G      9.2G    210.3G   4% /
tmpfs                    64.0M         0     64.0M   0% /dev
tmpfs                     3.9G         0      3.9G   0% /sys/fs/cgroup
/dev/sda2               231.3G      9.2G    210.3G   4% /tmp/test
/dev/sda2               231.3G      9.2G    210.3G   4% /etc/hosts
/dev/sda2               231.3G      9.2G    210.3G   4% /dev/termination-log
/dev/sda2               231.3G      9.2G    210.3G   4% /etc/hostname
/dev/sda2               231.3G      9.2G    210.3G   4% /etc/resolv.conf
shm                      64.0M         0     64.0M   0% /dev/shm
tmpfs                     3.9G     12.0K      3.9G   0% /var/run/secrets/kubernetes.io/serviceaccount
tmpfs                     3.9G         0      3.9G   0% /proc/acpi
tmpfs                    64.0M         0     64.0M   0% /proc/kcore
tmpfs                    64.0M         0     64.0M   0% /proc/keys
tmpfs                    64.0M         0     64.0M   0% /proc/timer_list
tmpfs                    64.0M         0     64.0M   0% /proc/sched_debug
tmpfs                     3.9G         0      3.9G   0% /proc/scsi
tmpfs                     3.9G         0      3.9G   0% /sys/firmware

```

You can see that the mount point `/tmp/test` exists, but interestingly its 210.3G , not 5 GB. This happens because the PersistentVolumeClaim specifies the minimum desired volume size. The `microk8s.io/hostpath` provisioner simply mounts the demo volume in it’s own working folder, which happens to be /var on this system. Therefore the free space shown is that of the `/var` partition.

The kubectl get persistentvolumes command is used to list all persistent volumes:
```
$ kubectl get persistentvolumes
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                               STORAGECLASS        REASON   AGE
pvc-26f88383-cd5d-4925-9327-468d8ead0dea   5G         RWO            Delete           Bound    default/tektoncd-volume-claim       tektoncd-class               74m
pvc-f1df910e-7837-4ad2-876b-2aa22236bb41   20Gi       RWX            Delete           Bound    container-registry/registry-claim   microk8s-hostpath            14h

```
## Check available persistent volumes and storage classes with the commands below:

```
kubectl get pv
kubectl get storageclasses
```

## PVC for tetkoncd

```
kubectl create configmap config-artifact-pvc \
                         --from-literal=size=10Gi \
                         --from-literal=storageClassName=tektoncd-class \
                         -o yaml -n tekton-pipelines | kubectl replace -f -

```