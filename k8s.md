# Kubernetes: how my app runs

Kubernetes, or K8s, manages containerized workloads across nodes. It is a platform-building tool, not automatically a complete PaaS. It supports service discovery/load balancing, storage integration, self-healing, scaling, configuration/secrets, and scheduled jobs.

**Memory cue:** image = packaged app, Pod = app's running unit, node = machine, control plane = coordinator.

Containers separate app dependencies while sharing a kernel. VMs include guest operating systems, such as those run through Hyper-V or VirtualBox. Kubernetes coordinates containers; it is not a container runtime like Docker or Podman. A cluster can also run on one machine for learning.

## Deployment flow

1. Containerize the app.
2. Make the image available to nodes through a registry, such as Docker Hub, ECR, or Artifact Registry, or load it into the local cluster.
3. Define Deployment and Service YAML.
4. Run `kubectl apply`.
5. Check Pods, Services, logs, and the endpoint.

```text
kubectl → API server validates/authenticates → desired state in etcd
Controllers reconcile desired versus actual state
Scheduler assigns new Pods to nodes
Node's kubelet → container runtime → running containers in Pods
```

These components coordinate through the API; they are not one synchronous command chain.

| Component | What it does |
| --- | --- |
| API server | Cluster API used by clients/components; can be replicated. |
| etcd | Stores cluster state; needs suitable backup/recovery. |
| Scheduler | Chooses nodes for unscheduled Pods using resources and constraints. |
| Controller manager | Runs reconciliation controllers, such as node, Job, EndpointSlice, and service-account controllers. |
| Cloud controller manager | Integrates cloud node lifecycle, routes, and load balancers where supported. |
| Kubelet | Node agent ensuring assigned workloads run. |
| Container runtime | Pulls images and starts containers. |

`kubectl` normally reads connection settings from `~/.kube/config`. The API lets you create, inspect, update, and delete resources. Some resource fields are immutable; Kubernetes objects are not all unchangeable. Aggregated means combined; unaggregated means kept separate.

![Cluster architecture](../.gitbook/assets/image-1.png)
![Architecture reference](../.gitbook/assets/image.png)

## Ports: why several numbers appear

| Name | Meaning | Example |
| --- | --- | --- |
| App port | Where the process listens. | `8001` |
| `containerPort` | Declares the container's intended port; does not start a listener. | `8001` |
| `targetPort` | Service forwards to this Pod port. | `8001` |
| Service `port` | Port clients use on the Service. | `80`, but configurable |
| `nodePort` | Port exposed on nodes for a NodePort Service. | `30007`, default range `30000–32767` |
| Ingress/load-balancer port | External entry port. | Often HTTP `80` / HTTPS `443` |

```text
Docker: laptop port → container port
K8s Service: client → Service port 80 → Pod targetPort 8001
Minikube NodePort: laptop → node address:30007 → Service → Pod
```

For the app variant listening on `8000`, use the matching target port. External access is not always port 80. [Service documentation](https://kubernetes.io/docs/concepts/services-networking/service/)

![Port reference](../.gitbook/assets/image-2.png)

## Local exercise reminders

- `eval $(minikube docker-env)` directs supported Docker commands to Minikube's Docker environment; `eval $(minikube docker-env -u)` restores it. Behavior depends on driver/runtime.
- The example `handled_by_pod` response showed a container hostname in Docker and a Pod name in Kubernetes, such as `fastapi-k8s-deployment-66f999fcb9-5ggzt`. Its parts reflect a Deployment/ReplicaSet-generated name, not evidence of app correctness.
- Delete a managed Pod and its controller creates a replacement to maintain, for example, two replicas.

## Command sheet

```sh
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get nodes
kubectl get all
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/bash
kubectl delete pod <pod-name>
kubectl apply -f deployment.yaml
kubectl apply -f .
kubectl apply -k <kustomization-folder>
kubectl port-forward service/<svc-name> 8001:80
```

Use `sh` if the image has no Bash. `get all` does not list every resource type; `apply -k` requires a Kustomization.

```sh
minikube start
minikube stop
minikube dashboard
minikube ip
minikube service <service-name> --url
minikube docker-env
minikube update-context

alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kd='kubectl describe'
```

`update-context` refreshes connection details after an address change. Helm packages the same resources using templates + values = installed release. See [Helm commands and chart exercise](helmchart.md).
