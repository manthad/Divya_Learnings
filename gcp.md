# GCP and GKE

## Networking reminders

- Example IPs: internal `10.0.1.5`, external `34.125.67.89`. The prefix determines whether `.0` identifies a subnet.
- CIDR defines a range: `192.168.0.0/24` contains 256 addresses before reservations. The first 24 bits are the network prefix.
- Primary range: `10.0.1.0/24`; secondary: `10.2.0.0/16`.
- A VPC is the cloud network. Custom mode uses `auto_create_subnetworks = false`; auto mode creates predefined regional subnets from `10.128.0.0/9`.
- Ranges need not be contiguous. Avoid overlaps for connected/peered networks.
- MTU is maximum packet size. GCP VPC default is `1460`; supported values are `1300–8896`, subject to connected-service constraints. [MTU reference](https://cloud.google.com/vpc/docs/mtu)
- Dual stack means IPv4 and IPv6. `enable_ula_internal_ipv6` concerns internal IPv6 allocation; subnet configuration is also needed.

```sh
gcloud compute networks list
gcloud compute networks describe <vpc-name>
```

## Terraform and GKE

| Resource / term | Meaning |
| --- | --- |
| `google_container_cluster` | GKE cluster. Location can be a zone or region. |
| `google_container_node_pool` | Worker-node group with its own settings. |
| `google_container_engine_versions` | Terraform data source for available versions.  |
| `remove_default_node_pool = true` | Remove the initial pool when managing a separate pool; set required initial settings too. |
| Cluster name | Label identifying the cluster. |
| Cluster endpoint | Address used to reach the Kubernetes API. |

**Memory cue:** name = building name; endpoint = address of its control-room entrance.

A regional cluster can have nodes in several zones. `--num-nodes` is per zone, not necessarily the whole cluster total; check node locations and cost. [Regional clusters](https://cloud.google.com/kubernetes-engine/docs/concepts/regional-clusters)

## FastAPI image to GKE

GKE needs an image it can pull from a registry; a laptop-only image is insufficient.

```sh
docker login
docker tag testk8s:latest manthad/testk8s:v1
docker push manthad/testk8s:v1

# Alternative: build for Intel/AMD nodes from an ARM Mac and push
docker buildx build --platform linux/amd64 -t manthad/testk8s:v1 --push .
```

Set that image in the Deployment. For a cloud external address, configure an appropriate `LoadBalancer` Service instead of the exercise's local NodePort.

```sh
gcloud container clusters create my-k8sfastapi --num-nodes=2 --region us-central1
gcloud container clusters get-credentials my-k8sfastapi --region=us-central1
kubectl create deployment fastapi-deployment --image=manthad/testk8s:v1
gcloud components update
```

`get-credentials` points local `kubectl` and Helm at GKE rather than Minikube. Deployment alone does not expose a LoadBalancer.

Alternative lab sizing; do not create the same cluster twice:

```sh
gcloud container clusters create my-k8sfastapi \
  --num-nodes=1 --machine-type=e2-medium \
  --disk-size=20GB --disk-type=pd-standard --region=us-central1

helm install my-gcp-release ./fastapichart
kubectl get svc -w
```

Use the actual Service's external IP to test. Avoid overlapping Helm and `kubectl create` ownership.

Cleanup and operation-control examples:

```sh
gcloud container clusters delete my-k8sfastapi --region=us-central1
gcloud container operations cancel <operation-id> --region=us-central1
```

Use your run's current operation ID.
