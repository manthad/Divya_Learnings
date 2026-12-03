# Helm charts

**Memory cue:** template = blank form, `values.yaml` = filled-in choices, release = installed result.

Helm packages Kubernetes resource definitions. It does not build the Docker image; cluster nodes need access to the image named in the chart.

## Chart files

| File / folder | Purpose |
| --- | --- |
| `Chart.yaml` | Chart metadata, including chart/app versions. |
| `values.yaml` | Defaults such as image repository/tag, replicas, and Service settings. |
| `templates/` | Templates for Deployment, Service, Ingress, and other resources. |

```sh
helm create mychart
```

Edit the actual values and template keys, not just the project-directory name. A typical image expression is:

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
```

It combines repository and tag, using `appVersion` if the tag is empty. The node runtime pulls that image. Configure Service port, target port, and NodePort consistently with the app and template.

## Install, check, and update

```sh
helm lint ./mychart
helm install myrelease ./mychart
helm list
kubectl get pods
kubectl get services

# After changing chart files or values
helm upgrade myrelease ./mychart
helm rollback myrelease <revision>
```

**Remember:** edit files, then upgrade. A release is named `myrelease`; generated Pods usually have longer names. Use `kubectl get pods`, not `helm get pods`.

Test the exercise's Service using its actual name:

```sh
kubectl port-forward service/myrelease-fastapichart 8005:80
```

Open `http://localhost:8005`. The Service name depends on the chart and release; use the name shown by `kubectl get services`.

## Stop versus remove

These are alternatives, not commands to run one after another:

| Goal | Command | Effect |
| --- | --- | --- |
| Remove release | `helm uninstall myrelease` | Removes release-managed resources, subject to retention behavior. Do not assume every stored volume is deleted. |
| Keep release but stop its replicas | `helm upgrade myrelease ./fastapichart --set replicaCount=0` | Requests zero replicas if the chart supports that value. |
| Stop local cluster | `minikube stop` | Stops Minikube. Start it again with `minikube start`; controllers reconcile workloads rather than freezing every process in place. |

[Helm guide](https://helm.sh/docs/intro/using_helm/)

## Kubernetes concepts behind the chart

- Kubernetes coordinates workloads across nodes, with load balancing, storage, self-healing, scaling, secrets/configuration, and Jobs/CronJobs.
- Horizontal scaling adds replicas or nodes; vertical scaling changes CPU/RAM allocation. Autoscaling must be configured.
- Containers separate app dependencies; VMs have a full guest OS. Kubernetes is the orchestrator, not the container engine.
- The API server handles requests; etcd stores state; controllers reconcile; the scheduler assigns Pods; kubelet and the runtime run containers.
- Node, Job, EndpointSlice, and service-account controllers handle different duties. A cloud controller integrates nodes, routes, and load balancers with the cloud provider.
- `kubectl` uses `~/.kube/config` to inspect/change resources, view logs, open shells, or forward ports. "Aggregated" means combined; "unaggregated" means separate.
- Some fields are immutable, but resources can often be updated through supported operations.

![Architecture reference](../.gitbook/assets/image.png)
![Cluster reference](../.gitbook/assets/image-1.png)

The full port, architecture, Minikube, and debugging reminders are in [Kubernetes notes](k8s.md).
