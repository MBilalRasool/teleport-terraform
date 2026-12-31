# Teleport on AWS with Terraform

Terraform code that deploys a single-node [Teleport](https://goteleport.com/) cluster on an EC2 instance, with a public DNS record in Route 53 and a Let's Encrypt TLS certificate. One `terraform apply` gives you a working Teleport access point for SSH and web login.

## Architecture

```mermaid
flowchart LR
    U[User / tsh client] -->|HTTPS 443| R[Route 53 A record]
    R --> E[EC2 instance<br/>Teleport Auth + Proxy]
    E -->|HTTP-01 challenge| L[Let's Encrypt]
    SG[Security group] -.-> E
    IAM[IAM instance profile] -.-> E
```

## What it creates

| Resource | File | Purpose |
|---|---|---|
| EC2 instance | `ec2.tf` | Runs Teleport, installed by the `teleport.tpl` user-data script |
| Security group | `sg.tf` | Opens the ports listed in `machine_ports` to `cidr_blocks` |
| IAM role and instance profile | `iam-role.tf` | Attached to the instance |
| Route 53 record | `route53.tf` | Points your domain at the instance's public IP |

On first boot the user-data script:

1. Installs the open-source edition of Teleport at the version you choose.
2. Requests a TLS certificate from Let's Encrypt with Certbot.
3. Generates `/etc/teleport.yaml` with your cluster name, public address and certificate.
4. Enables and starts the `teleport` service.

## Prerequisites

- Terraform 1.x
- AWS credentials configured (`aws configure` or environment variables)
- An existing Route 53 public hosted zone for your domain
- An existing EC2 key pair in the target region
- A default VPC in the target region

## Usage

1. Clone the repository.

   ```bash
   git clone https://github.com/MBilalRasool/teleport-terraform.git
   cd teleport-terraform
   ```

2. Set your values in `terraform.tfvars`.

   ```hcl
   key_pair              = "my-key-pair"
   aws-region            = "us-east-1"
   aws_route53_zone      = "example.com"
   route53_domain        = "teleport.example.com"
   teleport_cluster_name = "teleport.example.com"
   email_for_certbot     = "you@example.com"
   teleport_version      = "16.0.4"
   machine_ports         = [22, 80, 443]
   cidr_blocks           = ["203.0.113.10/32"]
   ```

3. Deploy.

   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

4. Wait a few minutes for the user-data script to finish, then create your first user on the instance.

   ```bash
   sudo tctl users add <username> --roles=editor,access --logins=root,ubuntu
   ```

   Open the signup link it prints, then log in at `https://<route53_domain>`.

## Inputs

| Variable | Default | Description |
|---|---|---|
| `key_pair` | `your-key-pair-name` | Name of an existing EC2 key pair |
| `aws-region` | `us-east-1` | AWS region to deploy in |
| `ami_id` | `ami-04a81a99f5ec58529` | Ubuntu AMI. AMI IDs are region-specific, so change this outside `us-east-1` |
| `instance_type` | `t3.micro` | EC2 instance type |
| `aws_route53_zone` | none | Name of your Route 53 hosted zone, for example `example.com` |
| `route53_domain` | none | Full domain name for the cluster, for example `teleport.example.com` |
| `route53_record_type` | `A` | DNS record type |
| `route53_ttl` | `300` | DNS record TTL in seconds |
| `ec2_public_ip` | `true` | Attach a public IP to the instance |
| `machine_ports` | `[22, 443]` | Inbound ports to open. Add `80` so Certbot can complete its challenge |
| `cidr_blocks` | `["0.0.0.0/0"]` | Source ranges allowed to reach those ports |
| `ingress_protocol` | `tcp` | Protocol for the inbound rules |
| `teleport_cluster_name` | `test-cluster` | Teleport cluster name |
| `email_for_certbot` | none | Email address for Let's Encrypt notices |
| `teleport_version` | `16.0.1` | Teleport version to install |

## Outputs

| Output | Description |
|---|---|
| `dns` | Domain name of the Teleport cluster |
| `ttl` | TTL of the DNS record |
| `public_ip` | Public IP of the instance |

## Security notes

- `cidr_blocks` applies to every port in `machine_ports`, including SSH. Port 443 must be reachable by your users and port 80 by Let's Encrypt, so restrict SSH separately or close port 22 once Teleport is working.
- Terraform state is stored locally. Use a remote backend such as S3 with state locking for shared use.
- This is a single-node setup meant for learning and small environments. It is not highly available.

## Troubleshooting

- **No certificate was issued.** Certbot needs port 80 open and the DNS record resolving before it runs. Check `/var/log/cloud-init-output.log`, then re-run the Certbot command from `teleport.tpl`.
- **Teleport is not running.** Check `sudo systemctl status teleport` and `sudo journalctl -u teleport`.

## Clean up

```bash
terraform destroy
```
