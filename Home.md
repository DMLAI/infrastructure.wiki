# Add node to cluster


Edit the .yaml file.

Should look something like the one below. Download the most recent .yaml from the repo. You will need to change the highlighted portions to one of the following:


    apiVersion: cluster.x-k8s.io/v1alpha2
    kind: Machine
    metadata:
      labels:
        cluster.x-k8s.io/cluster-name: workload-cluster-1
        cluster.x-k8s.io/control-plane: "true"
      name: workload-cluster-1-controlplane-0
      namespace: default
    spec:
      bootstrap:
        configRef:
          apiVersion: bootstrap.cluster.x-k8s.io/v1alpha2
          kind: KubeadmConfig
          name: workload-cluster-1-controlplane-0
          namespace: default
      infrastructureRef:
        apiVersion: infrastructure.cluster.x-k8s.io/v1alpha2
        kind: VSphereMachine
        name: workload-cluster-1-controlplane-0
        namespace: default
      version: 1.16.2

