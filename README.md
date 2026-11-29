# Three-Tier Web Application on AWS with Terraform, Ansible and GitHub Actions

A highly available web application on AWS. **Terraform builds** the infrastructure: an internet-facing Application Load Balancer sends traffic to web servers in private subnets across two Availability Zones, managed by an Auto Scaling group, with a PostgreSQL database on Amazon RDS in its own private subnets. **Ansible configures** the web servers over AWS Systems Manager Session Manager, with no SSH keys and no open SSH port. A **GitHub Actions pipeline** runs Terraform, logging in to AWS with **OIDC** (no stored access keys), with the **state in S3** and native state locking.

I wrote every resource, playbook and pipeline step myself from the Terraform Registry, Ansible and GitHub documentation, then deployed it, tested it (including a self-healing test, Ansible runs on the live servers and a state-locking test), and destroyed it.

## Architecture

```mermaid
flowchart TD
    U[Internet users] -->|HTTP 80| ALB[Application Load Balancer<br/>public subnets, 2 AZs]
    ALB -->|HTTP 80| ASG[Auto Scaling group<br/>2 web servers in private app subnets]
    ASG -->|PostgreSQL 5432| RDS[(RDS PostgreSQL 17<br/>private DB subnets)]
    ASG -->|HTTPS 443 for updates| NAT[NAT gateway<br/>public subnet]
    NAT --> IGW[Internet gateway]
    ASG -.->|reads DB password| SM[Secrets Manager]
    Admin[Administrator] -.->|Session Manager, no SSH| ASG
    Ansible[Ansible control node<br/>WSL Ubuntu] -.->|SSM connection, no SSH| ASG
    Ansible -.->|module files via pre-signed URLs| S3[(S3 bucket<br/>Ansible file transfer)]
    S3 -.-> ASG
```

| Layer | Subnets | AZ a | AZ b | Route to the internet |
|---|---|---|---|---|
| Public (ALB, NAT) | `public_a`, `public_b` | 10.1.1.0/24 | 10.1.2.0/24 | internet gateway |
| App (web servers) | `app_a`, `app_b` | 10.1.11.0/24 | 10.1.12.0/24 | NAT gateway (outbound only) |
| Database (RDS) | `db_a`, `db_b` | 10.1.21.0/24 | 10.1.22.0/24 | none |

VPC: `10.1.0.0/16` in `eu-west-2` (London). Each tier has its own route table, and every subnet is explicitly associated, so nothing depends on the VPC's main route table.

## What it builds

| File | Resources |
|---|---|
| `provider.tf` | Terraform `~> 1.15`, AWS provider `~> 6.0`, region `eu-west-2`, and the S3 backend for remote state |
| `network.tf` | VPC, 6 subnets, internet gateway, 3 route tables, 6 route table associations |
| `security.tf` | 3 security groups (ALB, app, DB), 3 ingress rules, 3 egress rules |
| `nat.tf` | Elastic IP and NAT gateway (with `depends_on` the internet gateway) |
| `database.tf` | DB subnet group and RDS PostgreSQL 17 (`db.t4g.micro`, 20 GB gp3, encrypted) |
| `iam.tf` | EC2 role, `AmazonSSMManagedInstanceCore` attachment, instance profile, inline policy to read only the DB secret |
| `compute.tf` | latest Amazon Linux 2023 arm64 AMI (read from a public SSM parameter), launch template |
| `user_data.sh` | start-up script: installs and enables Apache, then writes a page showing the instance ID and AZ (using IMDSv2) |
| `alb.tf` | target group with health check, Application Load Balancer, HTTP listener, Auto Scaling group |
| `ansible.tf` | private S3 bucket that Ansible's Session Manager connection uses to transfer files (`force_destroy` for lab clean-up) |
| `outputs.tf` | the load balancer's DNS name and the Ansible bucket's name |

## Configuration with Ansible

Terraform builds the servers; Ansible configures what runs inside them.

| File | Purpose |
|---|---|
| `ansible/inventory.aws_ec2.yml` | **dynamic inventory** (`amazon.aws.aws_ec2`): asks AWS for running instances tagged `Name = webapp-app` in `eu-west-2`, named by instance ID. Auto Scaling replaces instances, so no IDs are written down |
| `ansible/group_vars/aws_ec2.yml` | how to connect: `community.aws.aws_ssm` (Session Manager, no SSH), the region, the S3 transfer bucket, and the Python interpreter |
| `ansible/files/zz-hardening.conf` | `ServerTokens Prod`, so Apache no longer reveals its version |
| `ansible/webserver.yml` | ensures `httpd` is installed (`dnf`), running and enabled, and deploys the hardening file; a **handler** restarts Apache only when that file changes |

**How the connection works:** the control node uses the AWS CLI credentials, `boto3` and the `session-manager-plugin`. Ansible uploads each module to the S3 bucket and the instance downloads it through a short-lived pre-signed URL, so the instance role needs no S3 permissions, only outbound HTTPS (443) through the NAT gateway.

## Remote state and CI/CD

```mermaid
flowchart LR
    Dev[git push / Run workflow] --> GH[GitHub Actions runner]
    GH -->|OIDC token| STS[AWS STS<br/>AssumeRoleWithWebIdentity]
    STS -->|temporary credentials| GH
    GH -->|init / plan / apply| AWS[Project resources<br/>eu-west-2]
    GH <-->|state + lock file| S3[(S3 state bucket<br/>versioned, encrypted)]
    Laptop[My laptop] <-->|same state + lock| S3
```

### Bootstrap (`bootstrap/`)

The state bucket and the pipeline's IAM role must exist **before** the project can use them, so they live in a separate Terraform configuration with its own local state. It is applied once and never destroyed.

| File | Resources |
|---|---|
| `main.tf` | S3 state bucket (`bucket_prefix`, `prevent_destroy`), versioning, AES256 encryption, all four public access blocks |
| `github-oidc.tf` | the GitHub OIDC identity provider (brought under Terraform with an `import` block, because I had first created it in the console), the `webapp-github-action` role and its policy attachment |
| `outputs.tf` | the state bucket's name and the role's ARN |

The role's trust policy allows only `sts:AssumeRoleWithWebIdentity` from GitHub's OIDC provider, with two conditions: the audience must be `sts.amazonaws.com`, and the `sub` claim must be this repository's `main` branch. The repository was created after GitHub introduced immutable `sub` claims, so the claim includes the owner and repository IDs (`repo:owner@ID/repo@ID:ref:refs/heads/main`), which I looked up through the GitHub API.

### Remote state

The project's `provider.tf` has an `s3` backend: the state file lives in the bootstrap bucket under `three-tier-webapp/terraform.tfstate`, encrypted, with `use_lockfile = true`. Terraform takes a lock by creating a `.tflock` object with an S3 conditional write, so no DynamoDB table is needed. I moved the existing state with `terraform init -migrate-state`.

### Pipeline (`.github/workflows/terraform.yml`)

| Trigger | What runs |
|---|---|
| push to `main` that changes `terraform/**` | init, `fmt -check`, validate, plan |
| **Run workflow** → `plan` | the same checks and plan |
| **Run workflow** → `apply` | the checks and plan, then `terraform apply -auto-approve` |
| **Run workflow** → `destroy` | the checks and plan, then `terraform destroy -auto-approve` |

Steps: `actions/checkout`, `aws-actions/configure-aws-credentials` (role ARN and region, using the job's `id-token: write` permission), `aws sts get-caller-identity`, `hashicorp/setup-terraform` (pinned to 1.15.8), then the Terraform commands. Apply and destroy have `if: inputs.action == '...'`, so they never run on a push: applying this project costs money, so it only happens when I choose it.

## Security decisions

- **Security group chain, one port per rule.** Internet → ALB on 80 · ALB → app on 80 · app → DB on 5432. The app and DB rules use security group references, not IP ranges. The DB has no outbound rules, because it only replies. Terraform removes AWS's default allow-all outbound rule, so every outbound rule is written explicitly.
- **Private servers and database.** Web servers have no public IP. The database has `publicly_accessible = false` and sits in subnets with no internet route.
- **No SSH.** No key pair and no port 22. Administration is through Session Manager, using the instance role.
- **No password in code.** `manage_master_user_password = true`: RDS generates the password and stores it in Secrets Manager. It never appears in Terraform code or state.
- **Least privilege.** The web servers may call only `secretsmanager:GetSecretValue`, and only on the database's own secret ARN (not `"*"`).
- **IMDSv2 required.** `http_tokens = "required"` and a hop limit of 1 on the launch template.
- **Encryption at rest** on the database (`storage_encrypted = true`).
- **No long-lived keys in the pipeline.** GitHub Actions gets short-lived AWS credentials through OIDC. No access keys are stored in GitHub secrets, and only this repository's `main` branch can assume the role.
- **Protected state.** The state bucket is versioned, encrypted, blocks all public access and has `prevent_destroy`. State locking stops two runs from changing the infrastructure at the same time.
- **Git hygiene.** `.gitignore` excludes the state files and `.terraform/`. `.gitattributes` forces LF line endings, so `user_data.sh` cannot break on Linux after a checkout on Windows.

## How I tested it

| Test | How | Result |
|---|---|---|
| Load balancing across AZs | opened the ALB DNS name and refreshed | the page switched between two instance IDs in `eu-west-2a` and `eu-west-2b` |
| Server health | Session Manager → `systemctl status httpd`, `curl -I http://localhost` | Apache enabled and running, `200 OK` |
| Start-up script | `sudo tail /var/log/cloud-init-output.log` | packages installed through the NAT gateway, finished in about 37 seconds |
| **Self-healing** | stopped Apache on one instance | the target went unhealthy, the site stayed up on the other AZ, and the ASG (ELB health checks) replaced the instance automatically |
| App → database network path | `bash` `/dev/tcp` test to the RDS endpoint on 5432 | port open |
| Least privilege | read the DB secret (name only), then a wrong secret ID | the DB secret was allowed; the other request got `AccessDenied` |
| Ansible finds the servers | `ansible-inventory -i inventory.aws_ec2.yml --graph` | both instance IDs listed under `@aws_ec2` |
| Ansible reaches private servers with no SSH | `ansible aws_ec2 -i inventory.aws_ec2.yml -m ping` | `pong` from both instances over Session Manager |
| Hardening applied | ran `webserver.yml`, then `curl -sI` through the ALB, several times | `Server: Apache/2.4.x` became `Server: Apache` on both servers (`changed=2`: the file copy and the handler's restart) |
| Idempotency | ran `webserver.yml` a second time | `changed=0` on both servers, and the handler did not run |
| Pipeline logs in with OIDC | **Run workflow**, `aws sts get-caller-identity` step | `assumed-role/webapp-github-action/GitHubActions`, with no access keys in GitHub |
| Path filter | pushed a change to the workflow file only | no run started (only `terraform/**` triggers it) |
| Pipeline apply | **Run workflow** → `apply` | `Apply complete! Resources: 40 added`, and the site worked across both AZs |
| **State locking** | ran `terraform plan` on my laptop while the pipeline was applying | `Error acquiring the state lock` (S3 `412 PreconditionFailed`), lock held by the GitHub runner with `OperationTypeApply`; `aws s3 ls` showed the `.tflock` object, which was gone after apply |
| Shared state | `terraform plan` on my laptop after the pipeline's apply | `No changes`: the laptop and the runner read the same state |
| Pipeline destroy | **Run workflow** → `destroy`, then a laptop plan | `Resources: 40 destroyed`, then `40 to add` (empty state) |

## Deploy and destroy

Prerequisites: Terraform 1.15+, AWS CLI v2 configured with an IAM user or role (not root).

**Once only, the bootstrap.** This creates the state bucket and the pipeline role. Never destroy it.

```bash
cd bootstrap
terraform init
terraform apply
```

Put the `tfstate_bucket` output in the `backend "s3"` block of `terraform/provider.tf`, and the `github_action_role_arn` output in the workflow's `role-to-assume`.

**With the pipeline (normal way).** In GitHub: **Actions** → **Terraform** → **Run workflow** → choose `apply`. Later, choose `destroy` the same way.

**Or from a laptop**, which uses the same remote state and lock:

```bash
cd terraform
terraform init
terraform plan      # expect: 40 to add
terraform apply
```

Wait 3–5 minutes after `apply`, then open the `alb_dns_name` output with `http://` in a browser.

Then configure the servers with Ansible (control node prerequisites: Ansible with the `amazon.aws` and `community.aws` collections, `boto3`, and the `session-manager-plugin`). Put the `ansible_ssm_bucket` output into `ansible/group_vars/aws_ec2.yml` first.

```bash
cd ../ansible
ansible-inventory -i inventory.aws_ec2.yml --graph
ansible aws_ec2 -i inventory.aws_ec2.yml -m ping
ansible-playbook -i inventory.aws_ec2.yml webserver.yml
```

```bash
cd ../terraform
terraform destroy   # expect: 40 to destroy (or use Run workflow → destroy)
```

**Cost:** roughly 10–12p per hour while running (NAT gateway, ALB, RDS, two `t4g.micro` instances and public IPv4 addresses). I deploy it only for testing and destroy it the same day.

## Lab choices vs production

| In this lab | In production I would use |
|---|---|
| RDS Single-AZ | Multi-AZ, for automatic failover |
| One NAT gateway | one NAT gateway per AZ |
| HTTP only | HTTPS with an ACM certificate, and an 80 → 443 redirect |
| `skip_final_snapshot = true`, deletion protection off | a final snapshot, deletion protection, and `prevent_destroy` |
| Backups kept for 1 day | longer retention, based on the recovery requirements |
| `AdministratorAccess` on the pipeline role | a least-privilege policy with only the actions this project needs |
| Manual apply with `-auto-approve`, straight after the plan | the plan saved as a file and applied after a reviewer approves it (a GitHub environment with required reviewers) |
| One pipeline, one environment | separate state and roles for dev, staging and production |

## What's next

- **More Ansible:** patching and user management playbooks for the AWS servers (already practised in a local lab)
- **Version 2 of the app:** a page that reads from and writes to PostgreSQL
- **HTTPS:** an ACM certificate, a 443 listener and an 80 → 443 redirect
- **Pipeline review step:** save the plan and apply it only after approval