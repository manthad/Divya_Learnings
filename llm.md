# AWS and Terraform refresher

The original `llm.md` contained AWS/Terraform notes. That content is retained here; this file is not an LLM tutorial.

## The idea to remember

**AWS provides the resources. Terraform describes and creates them.** Like electricity, we rent infrastructure instead of building our own data centre. Terraform is the repeatable building plan.

AWS can host websites, databases, backups, and large photo collections. It offers fast provisioning, usage-based billing, and scaling when configured. Stopping EC2 stops its compute charge, but EBS storage and other allocated resources can still cost money. [EC2 billing reminder](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/how-ec2-instance-stop-start-works.html)

## Why use Terraform with AWS?

- Write infrastructure as code, or IaC, instead of repeating console clicks, sometimes called ClickOps.
- Use variables for similar development, staging, and production environments.
- Review `terraform plan` before `terraform apply` creates, updates, or deletes resources.
- Keep changes in Git to review who changed what and why.
- Recreate infrastructure for recovery or developer environments. Data, backups, secrets, and region availability still need planning.
- Provision many resources or microservice environments consistently. Matching infrastructure reduces differences; it does not guarantee an app works everywhere.

Reverting Git does not automatically restore deleted resources or data. Review the next plan before applying it.

## AWS services

| Service | Purpose | Memory cue |
| --- | --- | --- |
| EC2 | Virtual server with CPU and RAM. | Rented computer. |
| AMI | OS/software template used to launch instances. | Saved starting setup. |
| S3 | Objects such as photos, logs, and backups, accessed through APIs or permitted URLs. | Filing cabinet, not a normal disk. |
| EBS | Block storage attached to EC2. Survival after instance deletion depends on its settings. | Computer's disk. |
| VPC | Logically isolated network with chosen IP ranges, subnets, and routes. | Your section of a building. |
| IAM | Identities and allowed AWS actions. | Who can do what. |
| RDS | Managed relational database. | AWS helps operate the database infrastructure. |
| Route 53 | DNS links names such as `myapp.com` to destinations. | Name-to-address directory. |
| Secrets Manager | Stores and controls access to passwords and keys. | Fetch secrets instead of hardcoding. |

## VPC networking

| Component | Purpose |
| --- | --- |
| CIDR | IP range. `10.0.0.0/16` contains 65,536 addresses before subnet reservations. |
| Subnet | Smaller range inside the VPC. Routes determine connectivity. |
| Public subnet | Has an Internet Gateway route; often used for internet-facing load balancers. |
| Private subnet | Has no direct Internet Gateway route; often used for databases and internal apps. |
| Internet Gateway, IGW | Connects the VPC to the internet. IPv4 instances also need suitable addresses and traffic rules. |
| Route table | Directs packets. Local traffic stays in the VPC; a public internet route often uses `0.0.0.0/0 → IGW`. |
| NAT Gateway | Lets private IPv4 resources initiate internet connections, such as downloading updates. Public NAT uses a public subnet and IGW. |
| Security group | Allowed traffic for attached resources or network interfaces. |
| Network ACL, NACL | Traffic rules at subnet level. |

**Memory cue:** VPC = building, subnet = room, route table = directions, IGW = entrance, security group = door rules.

Private placement reduces direct exposure; it does not make a database impossible to attack. A VPC can also connect to an office through VPN or Direct Connect. [Internet access](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html), [NAT routing](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html)

## Keys, SSH, and traffic

- **SSH:** secure remote-login protocol. A key pair is one authentication method.
- **Public key:** placed on the server. Think of it as the lock.
- **Private key:** kept by you, often in a `.pem` file. Think of it as the key; do not share it.
- **Ingress:** incoming traffic, such as HTTP `80`, HTTPS `443`, or SSH `22` from approved sources.
- **Egress:** outgoing traffic; rules control where a resource may connect.

Private update flow: `Private server → NAT Gateway → IGW → internet → response returns`.

App flow: `User → public load balancer/web server → private database → response`.

In Terraform, look for `aws_internet_gateway`, `aws_route_table`, and `aws_nat_gateway` to understand these paths.

[Terraform notes](terraform/terraform_notes.md) · [Contents](index.md)
