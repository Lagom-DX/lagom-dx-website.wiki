# Install microk8s using multipass on windows
## Recomended mem is 8G and disk is 60G. Note disk cannot be increased later so make sure to start with large one. 

``` 
multipass launch 20.04 --name lagom-dx4 --mem 8G --disk 60G --cpus 4 

```

## Add a use with sudo previlages
```
multipass exec lagom-dx4 -- sudo useradd -m  kiran -s /bin/bash 
multipass exec lagom-dx4  -- sudo usermod -aG sudo kiran
multipass exec lagom-dx4 -- sudo passwd kiran
```
## Access the shell
```
multipass shell lagom-dx4
```

## Find the ip of the VM
```
multipass list

    Name                    State             IPv4             Image
    lagom-dx4               Running           172.17.222.174   Ubuntu 20.04 LTS

```

## Install microk8s

```
multipass exec lagom-dx4 -- sudo snap install microk8s --classic
multipass exec lagom-dx4 -- sudo iptables -P FORWARD ACCEPT
multipass exec lagom-dx4 -- sudo usermod -a -G microk8s ubuntu
multipass exec lagom-dx4 -- sudo chown -f -R ubuntu ~/.kube
multipass exec lagom-dx4 -- sudo usermod -a -G microk8s kiran
multipass exec lagom-dx4 -- sudo sudo chown -f -R kiran ~/.kube


multipass exec lagom-dx4 -- /snap/bin/microk8s.status
```

### Find your ip address 
```
multipass info lagom-dx4 | grep IPv4 | awk '{ print $2 }'
```

## Enable dashboard 
Following commands should be executed in the ssh terminal.
```
microk8s.enable dns dashboard rbac registry
alias kubectl='microk8s kubectl'
```

## Setup the dash board 
```
microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443 --address 0.0.0.0

OR 

nohup /snap/bin/microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443 --address 0.0.0.0 &

nohup /snap/bin/microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443 --address 0.0.0.0 > /home/kiran/proxylogs/dashboard.out &

microk8s kubectl edit deployment/kubernetes-dashboard --namespace=kube-system
kubectl create serviceaccount kubeadmin -n kube-system
kubectl create clusterrolebinding kubeadmin --clusterrole=cluster-admin --serviceaccount=kube-system:kubeadmin


```
### You can grant full admin privileges to Dashboard's Service Account by creating below ClusterRoleBinding. Copy the YAML file based on chosen installation method and save as, i.e. dashboard-admin.yaml. Use kubectl create -f dashboard-admin.yaml to deploy it. Afterwards you can use Skip option on login page to access Dashboard.

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubernetes-dashboard-head
  namespace: kubernetes-dashboard-head
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: kubernetes-dashboard-head
    namespace: kubernetes-dashboard-head

```

## Find the kube admin token option one
```
token=$(microk8s kubectl -n kube-system get secret | grep kubeadmin-token | cut -d " " -f1)
microk8s kubectl -n kube-system describe secret $token
```
## Find the kube admin token option two
```
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep kubeadmin | awk '{print $1}')

```
## Find the kube admin token option three
```
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep kubeadmin | awk '{print $1}') | grep token: | awk '{print $2}'
```

## Ultimate guide to dashboard

https://www.replex.io/blog/how-to-install-access-and-add-heapster-metrics-to-the-kubernetes-dashboard

## Install podman
```
. /etc/os-release
sudo sh -c "echo 'deb https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/xUbuntu_${VERSION_ID}/ /' > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list"
curl -L https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/xUbuntu_${VERSION_ID}/Release.key | sudo apt-key add -
sudo apt-get update -qq
sudo apt-get -qq -y install podman
```

## Install buildah
```
.  /etc/os-release
sudo sh -c "echo 'deb http://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/x${ID^}_${VERSION_ID}/ /' > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list"
wget -nv https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable/x${ID^}_${VERSION_ID}/Release.key -O Release.key
sudo apt-key add - < Release.key
sudo apt-get update -qq
sudo apt-get -qq -y install buildah
```

## sbt scala java with graalvm

```
podman run -it --rm docker.io/hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 java  -version
podman run -it --rm docker.io/hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 scala  -version
podman run -it --rm docker.io/hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 sbt  -version
podman run -it --rm docker.io/hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 /bin/sh -c "(cd / && pwd)"
podman run -it --rm --mount=type=bind,source=.,destination=/root/workspace hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 /bin/sh -c "(cd workspace && pwd && ls)"

podman run -it --rm --mount=type=bind,source=.,destination=/root/workspace hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 /bin/sh -c "cd /root/workspace && /root/workspace/build.sh"

podman run -it --rm --user=sbtuser  --mount=type=bind,source=.,destination=/root/workspace hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 /bin/sh -c "echo ~"

```

```
kiran@lagom-dx4:~$ podman run -it --rm hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 java  -version
openjdk version "11.0.6" 2020-01-14
OpenJDK Runtime Environment GraalVM CE 20.0.0 (build 11.0.6+9-jvmci-20.0-b02)
OpenJDK 64-Bit Server VM GraalVM CE 20.0.0 (build 11.0.6+9-jvmci-20.0-b02, mixed mode, sharing)
kiran@lagom-dx4:~$ podman run -it --rm hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 scala  -version
Scala code runner version 2.13.2 -- Copyright 2002-2020, LAMP/EPFL and Lightbend, Inc.
kiran@lagom-dx4:~$ podman run -it --rm hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 sbt  -version
sbt version in this project: 1.3.10
sbt script version: 1.3.10
kiran@lagom-dx4:~$ podman run -it --rm hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 uname -a
Linux cb6276133dde 5.4.0-29-generic #33-Ubuntu SMP Wed Apr 29 14:32:27 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
kiran@lagom-dx4:~$ uname -a
Linux lagom-dx4 5.4.0-29-generic #33-Ubuntu SMP Wed Apr 29 14:32:27 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
kiran@lagom-dx4:~$ podman run -it --rm hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 bash
bash-4.2# uname -a
Linux 968a5102d995 5.4.0-29-generic #33-Ubuntu SMP Wed Apr 29 14:32:27 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

```
## Compile a java source file

```
podman run -it --rm --mount=type=bind,source=.,destination=/root/workspace hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 /bin/sh -c "cd /root/workspace && /root/workspace/build.sh"


```

## Play application with podman and hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2
```
sbt new playframework/play-scala-seed.g8

podman run -it --rm -v /home/kiran/workspace:/home/sbtuser/workspace \
-v /home/kiran/.ivy2:/home/sbtuser/.ivy2 \
hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2 /bin/sh -c "cd /home/sbtuser/workspace/playapp && \ 
sbt new playframework/play-scala-seed.g8"

podman run -it --rm \
 -v /home/kiran/workspace:/home/sbtuser/workspace \
 -v /home/kiran/.ivy2:/home/sbtuser/.ivy2 \
 -p 9000:9000 \
 hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2  /bin/sh -c "cd /home/sbtuser/workspace/playapp/play-scala-seed &&  ls && \
 sbt run"
 
podman run -it --rm \
 -v /home/kiran/workspace:/home/sbtuser/workspace \
 -v /home/kiran/.ivy2:/home/sbtuser/.ivy2 \
 -v /home/kiran/.cache:/home/sbtuser/.cache \
 -v /home/kiran/.sbt:/home/sbtuser/.sbt \
 -p 9000:9000 \
 hseeberger/scala-sbt:graalvm-ce-20.0.0-java11_1.3.10_2.13.2  /bin/sh -c "cd /home/sbtuser/workspace/playapp/play-scala-seed &&  ls && \
 sbt  run"


``` 
## Busy box vs Ubuntu, BusyBox is faster
```
time podman run -it --rm  \
  -v /home/kiran/workspace:/home/sbtuser/workspace \
  -v /home/kiran/.ivy2:/home/sbtuser/.ivy2 \
  busybox \
  ls /home/sbtuser/workspace

real    0m2.358s
user    0m0.580s
sys     0m1.272s

time podman run -it --rm  \
  -v /home/kiran/workspace:/home/sbtuser/workspace \
  -v /home/kiran/.ivy2:/home/sbtuser/.ivy2 \
  ubuntu:20.04 \
  ls /home/sbtuser/workspace

real    0m0.837s
user    0m0.130s
sys     0m0.360s


```
## kube config sync 
```
microk8s.kubectl config view --raw > $HOME/.kube/config

```

## Expose kubernetes-dashboard using ingress
```
WIP

```