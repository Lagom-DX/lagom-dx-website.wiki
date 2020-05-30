## Setup mysql
Create a StorageClass `openemr-storage-class.yaml`

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: openemr-storage-class
provisioner: microk8s.io/hostpath
reclaimPolicy: Delete
volumeBindingMode: Immediate
```
Create a PersistentVolume for the database `openemr-db-pvc.yaml`

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name:  openemr-db-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: openemr-storage-class
  resources:
    requests:
      storage: 5G
```
## Using helm
```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm upgrade -i  openemr-db \
  --set rootUser.password=openemr\
  --set db.user=openemr \
  --set db.name=openemr \
  --set db.password=openemr \
    bitnami/mariadb

kubectl get pods -w --namespace idaas-connect -l release=openemr-db
```
## Install phpMyadmin
```
helm install  myadmin \
  --set db.host=openemr-db-mariadb.idaas-connect.svc.cluster.local\
  --set service.type=NodePort \
  --set ingress.enabled=true \
  --set ingress.hosts[0].name=myadmin.13.67.138.157.nip.io \
    bitnami/phpmyadmin

```
LAST DEPLOYED: Sat May 30 11:32:21 2020
NAMESPACE: idaas-connect
STATUS: deployed
REVISION: 1
NOTES:
Please be patient while the chart is being deployed

Tip:

  Watch the deployment status using the command: kubectl get pods -w --namespace idaas-connect -l release=openemr-db

Services:

  echo Master: openemr-db-mariadb.idaas-connect.svc.cluster.local:3306
  echo Slave:  openemr-db-mariadb-slave.idaas-connect.svc.cluster.local:3306

Administrator credentials:

  Username: root
  Password : $(kubectl get secret --namespace idaas-connect openemr-db-mariadb -o jsonpath="{.data.mariadb-root-password}" | base64 --decode)

To connect to your database:

  1. Run a pod that you can use as a client:

      kubectl run openemr-db-mariadb-client --rm --tty -i --restart='Never' --image  docker.io/bitnami/mariadb:10.3.23-debian-10-r0 --namespace idaas-connect --command -- bash

  2. To connect to master service (read/write):

      mysql -h openemr-db-mariadb.idaas-connect.svc.cluster.local -uroot -p openemr

  3. To connect to slave service (read-only):

      mysql -h openemr-db-mariadb-slave.idaas-connect.svc.cluster.local -uroot -p openemr

To upgrade this helm chart:

  1. Obtain the password as described on the 'Administrator credentials' section and set the 'rootUser.password' parameter as shown below:

      ROOT_PASSWORD=$(kubectl get secret --namespace idaas-connect openemr-db-mariadb -o jsonpath="{.data.mariadb-root-password}" | base64 --decode)
      helm upgrade openemr-db bitnami/mariadb --set rootUser.password=$ROOT_PASSWORD


## Install notes 
NAME: myadmin
LAST DEPLOYED: Sat May 30 11:50:39 2020
NAMESPACE: idaas-connect
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
1. Get the application URL by running these commands:
  You should be able to access your new phpMyAdmin installation through
  http://your-cluster-ip


  Find out your cluster ip address by running:
  $ kubectl cluster-info



2. How to log in


phpMyAdmin has been configured to connect to a database in openemr-db-mariadb.idaas-connect.svc.cluster.local
with port 3306
Please login using a database username and password.


** Please be patient while the chart is being deployed **

## OpenEMR front end 
