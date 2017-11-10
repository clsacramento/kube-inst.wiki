# Deploy kubernetes federation on on-premise cloud

## Prerequisites
* Working kubernetes cluster

## Download kubefed
    $ curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/kubernetes-client-linux-amd64.tar.gz
    $ tar -xzvf kubernetes-client-linux-amd64.tar.gz
    $ sudo cp kubernetes/client/bin/kubefed /usr/local/bin
    $ sudo chmod +x /usr/local/bin/kubefed

## Setup etcd-operator
1. Clone etcd-operator repo
```
git clone https://github.com/coreos/etcd-operator.git
```

2. Setup RBAC rules
```
$ kubectl config use-context kubernetes
$ etcd-operator/example/rbac/create_role.sh
```

3. Create a deployment for etcd operator
```
$ kubectl create -f etcd-operator/example/deployment.yaml
```

4. Check if etcd operator created a Kubernetes Custom Resource Definition (CRD)
```
$ kubectl get customresourcedefinitions
NAME                                    AGE
etcdclusters.etcd.database.coreos.com   18s
```

# Setup an etcd cluster
1. Create an etcd cluster
```
$ kubectl create -f etcd-operator/example/example-etcd-cluster.yaml
```

2. Test if it is working
```
$ kubectl run --rm -i --tty fun --image quay.io/coreos/etcd --restart=Never -- /bin/sh
/ # ETCDCTL_API=3 etcdctl --endpoints http://example-etcd-cluster-client:2379 put foo bar
OK
```
## Deploy CoreDNS
    $ cat Values.yaml
    isClusterService: false
    serviceType: "NodePort"
    middleware:
      kubernetes:
        enabled: false
      etcd:
        enabled: true
        zones:
        - "example.com."
        endpoint: "http://example-etcd-cluster-client:2379"

    $ helm install --name coredns -f Values.yaml stable/coredns

## Create CoreDNS configuration file:
    $ cat coredns-provider.conf
    [Global]
    etcd-endpoints = http://example-etcd-cluster-client:2379
    zones = example.com.
    coredns-endpoints = 10.1.0.17:30267

## Deploy federation
    $ kubefed init federation --host-cluster-context="kubernetes" --dns-provider="coredns" --dns-provider-config="$HOME/coredns-provider.conf" --dns-zone-name="example.com." --api-server-service-type="NodePort" --etcd-persistent-storage=false

## Add proxy to the federation controller manager. Skip this step if you don't need a proxy.
    $ kubectl edit deployment/federation-controller-manager -n federation-system

Update the configuration

    env:
    - name: http_proxy
      value: http://proxy.sdc.hp.com:8080/
    - name: https_proxy
      value: http://proxy.sdc.hp.com:8080/
    - name: no_proxy
      value: NO_PROXY=127.0.0.1,localhost,federation-apiserver,10.96.0.1,10.1.0.21

## Modify the local kubeconfig file to add the clusters,users and contexts for all the clusters
    $ kubectl config set-cluster --certificate-authority=certificate-authority-data --embed-certs=true --server='https://myk8sclust-myresourcegroup-7c08a0mgmt.westeurope.cloudapp.azure.com' azure
    $ kubectl config set-credentials azure --client-certificate=client-certificate-data --client-key=client-key-data --embed-certs=true
    $ kubectl config set-context --cluster=azure --user=azure azure

The final result should be something similar to the following:

    [centos@miguel-federation-1 certs]$ kubectl config view
    apiVersion: v1
    clusters:
    - cluster:
        certificate-authority-data: REDACTED
        server: https://myk8sclust-myresourcegroup-7c08a0mgmt.westeurope.cloudapp.azure.com
      name: azure
    - cluster:
        certificate-authority-data: REDACTED
        server: https://10.1.0.21:31222
      name: federation
    - cluster:
        certificate-authority-data: REDACTED
        server: https://10.1.0.21:6443
      name: kubernetes
    contexts:
    - context:
        cluster: azure
        user: azure
      name: azure
    - context:
        cluster: federation
        user: federation
      name: federation
    - context:
        cluster: kubernetes
        user: kubernetes-admin
      name: kubernetes
    current-context: federation
    kind: Config
    preferences: {}
    users:
    - name: azure
      user:
        client-certificate-data: REDACTED
        client-key-data: REDACTED
    - name: federation
      user:
        client-certificate-data: REDACTED
        client-key-data: REDACTED
    - name: kubernetes-admin
      user:
        client-certificate-data: REDACTED
        client-key-data: REDACTED

## Do the following steps **only** if you are adding an Azure cluster to the federation
[Original workaround](https://github.com/xtophs/k8s-setup-federation-cluster)

1. Create a Permissive Cluster Role binding in Azure

```
    $ kubectl create clusterrolebinding permissive-binding   --clusterrole=cluster-admin   --user=client --user=kubeconfig   --group=system:serviceaccounts
    clusterrolebinding "permissive-binding" created
```

Note: without the permissive binding, you'll encounter an error like:

    F0607 16:41:25.631652    9130 helpers.go:120] Error from server (Forbidden): roles.rbac.authorization.k8s.io "federation-system:federation-controller-manager" is forbidden: attempt to grant extra privileges: [{[get] [] [secrets] [] []} {[list] [] [secrets] [] []} {[watch] [] [secrets] [] []}] user=&{client  [system:authenticated] map[]} ownerrules=[] ruleResolutionErrors=[]

2. Configure the apiserver for RBAC. Edit ```/etc/kubernetes/manifests/kube-apiserver.yaml``` to start the apiserver with ```--authorization-mode=RBAC```:

```
[...]
spec:
  hostNetwork: true
  containers:
    - name: "kube-apiserver"
      image: "gcrio.azureedge.net/google_containers/hyperkube-amd64:v1.7.7"
      command:
        - "/hyperkube"
        - "apiserver"
        - "--authorization-mode=RBAC"
[...]
```

3. Reboot

```
$ sudo reboot
```

## Join all clusters
    $ kubectl config use-context=federation
    $ kubefed --context=federation join kubernetes --cluster-context=kubernetes --host-cluster-context=kubernetes
    $ kubefed --context=federation join azure --cluster-context=azure --host-cluster-context=kubernetes