SETUP on VirtualBox Cluster
============================

Your Kubernetes master has initialized successfully!

To start using your cluster, you need to run the following as a regular user:
```
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
````

You should now deploy a pod network to the cluster.
Run `kubectl apply -f [podnetwork].yaml` with one of the options listed at:
  `https://kubernetes.io/docs/concepts/cluster-administration/addons/`

You can now join any number of machines by running the following on each node
as root:
```
  kubeadm join 192.168.192.3:6443 --token q88cks.inw0589lmrs5upi5 --discovery-token-ca-cert-hash sha256:a9f3febbb81a0ef191d9ba4f3aaaa44ff6dd46ad43f2c98d87c2e07311c2d5b1
```  

SETUP on Pi Cluster
============================

our Kubernetes master has initialized successfully!

To start using your cluster, you need to run the following as a regular user:
```
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
````
You should now deploy a pod network to the cluster.
Run `kubectl apply -f [podnetwork].yaml` with one of the options listed at:
  `https://kubernetes.io/docs/concepts/cluster-administration/addons/`

You can now join any number of machines by running the following on each node
as root:
```
  kubeadm join 192.168.192.4:6443 --token rodnbv.sovdxtux8xgmcdvj --discovery-token-ca-cert-hash sha256:c4cdcde630d217f6e0346c6d137e4faefe0069c75d2c1908366830327a78ee6b
```
**If you want to integrate a new worker node and it has been a while since the cluster was created you must first generate a new token at the master. The error messages tells you how to do that.**
