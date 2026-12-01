# devops-todo-app

**English** | [Русский](README.ru.md)

![CI/CD](https://github.com/madimuk/devops-todo-app/actions/workflows/ci-cd.yml/badge.svg)

An end-to-end DevOps project: taking a simple Flask application from `git push` to a running server on AWS, with containerization, Infrastructure as Code, CI/CD, monitoring and Kubernetes.

The application itself is intentionally simple (a todo list on Flask + PostgreSQL). The focus of the project is not the code but **how the code is built, delivered and observed in production**.

## Architecture

```mermaid
flowchart LR
    dev[Developer] -->|git push| gh[GitHub repo]
    gh --> ci[GitHub Actions<br/>lint → build]
    ci -->|docker push| reg[(ghcr.io<br/>image :latest + :sha)]

    subgraph AWS["AWS · eu-central-1 (provisioned by Terraform)"]
        direction TB
        subgraph VPC["VPC 10.0.0.0/16 · public subnet · IGW · Security Group"]
            ec2[EC2 Ubuntu 24.04<br/>Docker + Compose]
            ec2 --- app[Flask app :5000]
            app --- db[(PostgreSQL 16)]
            ec2 --- prom[Prometheus<br/>127.0.0.1:9090]
            ec2 --- graf[Grafana<br/>127.0.0.1:3000]
            ec2 --- node[node_exporter]
        end
    end

    reg -->|docker pull| ec2
    ans[Ansible<br/>site.yml] -->|SSH| ec2
    prom -->|scrape /metrics| app
    prom -->|scrape| node
    graf --> prom
    user[User] -->|HTTP :5000| app
    user -.->|SSH tunnel| graf
```

## Tech stack

| Layer | Technology | What was done |
|---|---|---|
| Application | Python, Flask, PostgreSQL | Todo CRUD, configuration via environment variables, DB connection retry |
| Containers | Docker, Docker Compose | Image based on `python:3.12-slim` with a cached dependency layer; DB healthcheck and `depends_on: service_healthy` |
| IaC | Terraform | Remote state in S3 (versioning, encryption, native locking via `use_lockfile`); VPC, subnet, IGW, route table, Security Group, SSH key pair, EC2; Ubuntu AMI resolved via a `data` source instead of a hardcoded ID |
| Configuration | Ansible | Terraform only provisions infrastructure; the server is configured by an idempotent playbook (`ansible/site.yml`). Role `docker`: Docker Engine + Compose plugin from the official repo, service enabled, `ubuntu` in the `docker` group. Role `app`: renders `docker-compose.yml` from a Jinja2 template, starts app + PostgreSQL via `community.docker.docker_compose_v2`, waits for `/health`. Role `monitoring`: Prometheus + Grafana + node_exporter as a separate Compose project joined to the app network, config change triggers a handler restart. Secrets (DB and Grafana passwords) stored in `ansible-vault` |
| IaC test environment | LocalStack | Terraform debugged locally at zero AWS cost |
| CI/CD | GitHub Actions | `flake8` → image build → Trivy scan → push to ghcr.io from `main` only; pull requests are built and scanned but not published; `ansible-lint` (production profile) on every push/PR |
| Security | Trivy, Dependabot | Image scan blocks HIGH/CRITICAL vulnerabilities with an available fix; third-party actions pinned by commit SHA; weekly Dependabot PRs for actions, pip and the base image |
| Cloud access | GitHub OIDC → AWS STS | `terraform plan` runs in CI with short-lived credentials from an IAM role — no AWS access keys stored in GitHub; trust policy pinned to this repo (`main` and pull requests) via the immutable `sub` claim |
| Registry | GitHub Container Registry | `latest` and short commit SHA tags, so any version can be rolled back to |
| Monitoring | Prometheus, Grafana, node_exporter | `/metrics` endpoint via `prometheus-flask-exporter`; locally — Prometheus + Grafana in Docker Compose; on EC2 — deployed by Ansible, host metrics via node_exporter, 7-day retention, Grafana datasource provisioned, UIs bound to `127.0.0.1` and reached via SSH tunnel |
| Orchestration | Kubernetes (minikube), NGINX Ingress | Namespace, Secret, PostgreSQL with a PVC, app Deployment with 2 replicas and readiness/liveness probes on `/health`, Ingress |

## CI/CD pipeline

```mermaid
flowchart LR
    push[push / PR to main] --> lint[lint<br/>flake8]
    lint --> build[build<br/>Docker Buildx + GHA cache]
    build --> scan[Trivy scan<br/>HIGH/CRITICAL = fail]
    scan -->|push to main only| publish[push to ghcr.io<br/>:latest, :sha-xxxxxxx]
    lint --> plan[terraform plan<br/>OIDC → AWS, read-only role]
    push --> alint[ansible-lint<br/>production profile]
```

- `lint` and `build` run sequentially (`needs: lint`), so broken code never becomes an image.
- The image is scanned by Trivy **before** it is pushed: a vulnerable image never reaches the registry.
- For pull requests the image is built but not published: the Dockerfile is validated without cluttering the registry.
- Authentication to ghcr.io uses the built-in `GITHUB_TOKEN` with least-privilege permissions (`packages: write`).
- Docker layer cache is stored in the GitHub Actions cache to speed up rebuilds.
- `ansible-lint` runs as an independent job with a pinned version; collections come from `ansible/requirements.yml`. The vault is never decrypted in CI — a dummy `ANSIBLE_VAULT_PASSWORD_FILE` overrides the local path from `ansible.cfg`.

### Keyless AWS access via OIDC

The `terraform-plan` job gets AWS credentials without any stored secrets: GitHub issues a short-lived OIDC token (`id-token: write`), AWS STS exchanges it for temporary credentials of the `github-actions-devops-todo-plan` role.

```
"Arn": "arn:aws:sts::965317436147:assumed-role/github-actions-devops-todo-plan/GitHubActions"
```

- The OIDC provider and the role live in a separate Terraform stack, [`terraform/github-oidc/`](terraform/github-oidc/), with its own state key, so `terraform destroy` of the app environment never removes CI access.
- Trust policy checks `aud = sts.amazonaws.com` and `sub` for `main` and pull requests of this repository only.
- The role is read-only (`ReadOnlyAccess`) plus write access to the state lock file only.
- `aws-actions/configure-aws-credentials` and `hashicorp/setup-terraform` are pinned by commit SHA.
- The SSH public key is passed as the `ssh_public_key` variable: locally from `terraform.tfvars` (git-ignored), in CI from the GitHub Variable `SSH_PUBLIC_KEY` (`TF_VAR_ssh_public_key`), so the plan in CI matches the local one.

## Repository layout

```
.
├── app.py                      # Flask application
├── templates/                  # HTML templates
├── requirements.txt
├── Dockerfile
├── docker-compose.yml          # app + PostgreSQL
├── .github/workflows/ci-cd.yml # CI/CD pipeline
├── terraform/                  # AWS infrastructure (+ LocalStack guide)
│   └── github-oidc/            # OIDC provider + IAM role for GitHub Actions (separate state)
├── ansible/                    # server configuration
│   ├── ansible.cfg
│   ├── site.yml                # playbook
│   ├── requirements.yml        # Ansible collections (community.docker)
│   ├── group_vars/app/         # vars.yml + vault.yml (encrypted DB and Grafana passwords)
│   └── roles/
│       ├── docker/             # Docker Engine + Compose plugin
│       ├── app/                # docker-compose template, app + PostgreSQL, health check
│       └── monitoring/         # Prometheus + Grafana + node_exporter on EC2
├── docker-compose.ghcr-test.yml # run the published image from ghcr.io locally
├── monitoring/prometheus.yml   # Prometheus scrape config
└── k8s/                        # Kubernetes manifests (namespace → secret → postgres → app → ingress)
```

## Quick start

### Locally with Docker Compose

```bash
git clone https://github.com/madimuk/devops-todo-app.git
cd devops-todo-app
docker compose up -d
# app:        http://localhost:5000
# metrics:    http://localhost:5000/metrics
# Prometheus: http://localhost:9090
# Grafana:    http://localhost:3000 (admin / admin)
```

### Prebuilt image from the registry

```bash
docker pull ghcr.io/madimuk/devops-todo-app:latest
```

### AWS infrastructure

```bash
cd terraform
# terraform.tfvars (git-ignored):
#   ssh_public_key = "ssh-ed25519 AAAA... aws-devops-todo"
terraform init
terraform plan
terraform apply
terraform output instance_public_ip
```

### Server configuration (Ansible)

```bash
cd ansible
# inventory.ini (git-ignored):
#   [app]
#   <instance_public_ip>
# vault password is kept outside the repo, path set in ansible.cfg:
#   ~/.ansible/vault_pass_devops_todo  (chmod 600)
ansible all -m ping
ansible-galaxy collection install -r requirements.yml
ansible-lint                # must pass the production profile
ansible-playbook site.yml   # second run must report changed=0 (idempotency)
curl http://<instance_public_ip>:5000/health   # {"status":"ok"}
```

The DB port (5432) is not published: PostgreSQL is reachable only from the app container on the Docker network.

Prometheus (9090) and Grafana (3000) listen on `127.0.0.1` only and are not opened in the Security Group — open them through an SSH tunnel:

```bash
ssh -i ~/.ssh/aws-devops-todo -N -L 3000:localhost:3000 -L 9090:localhost:9090 ubuntu@<instance_public_ip>
# Prometheus targets: http://localhost:9090/targets  (todo-app, node, prometheus — UP)
# Grafana:            http://localhost:3000  (admin / password from vault; Prometheus datasource is provisioned)
```

Always clean up after experiments:

```bash
cd terraform && terraform destroy
```

### Kubernetes (minikube)

```bash
minikube start
minikube addons enable ingress
kubectl apply -f k8s/
kubectl get pods -n devops-todo-app
echo "$(minikube ip) todo-app.local" | sudo tee -a /etc/hosts
# app: http://todo-app.local
```

A detailed Terraform guide, including running against LocalStack, is in [terraform/README.md](terraform/README.md) (in Russian).

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `DB_HOST` | `localhost` (`db` in Docker) | Database host |
| `DB_PORT` | `5432` | Database port |
| `DB_NAME` | `tododb` | Database name |
| `DB_USER` | `postgres` | Database user |
| `DB_PASSWORD` | `postgres` | Database password (local development only) |

## Problems solved

Real issues hit during the build and how they were fixed.

**Prometheus: targets in DOWN state**
- *Symptom:* Prometheus could not scrape the application metrics.
- *Cause:* the target in `prometheus.yml` pointed to `localhost`. Inside a container, `localhost` is the Prometheus container itself, not the application.
- *Fix:* use the Docker Compose service name (`app:5000`); containers on the same network resolve each other through Docker's built-in DNS.

**prometheus-flask-exporter failing in debug mode**
- *Symptom:* metric registration errors.
- *Cause:* the Flask debug reloader runs two processes (a file watcher and the application itself), so the exporter was initialized twice.
- *Fix:* disable the reloader (debug mode is never used in production anyway).

**Terraform: AMI lookup on LocalStack**
- *Cause:* LocalStack does not emulate all public AMIs, so the image lookup behaved differently than on real AWS.
- *Fix:* use LocalStack for syntax and logic, verify the AMI lookup against real AWS.

**Trivy: 54 vulnerabilities in Go libraries in a Python image**
- *Cause:* `COPY . .` copied the whole build context into the image, including the Terraform AWS provider binary from `terraform/.terraform/`.
- *Fix:* explicit `COPY` of application files only, plus an extended `.dockerignore`.

**Trivy: HIGH CVE in `zlib1g` from the base image**
- *Fix:* `apt-get upgrade` in the Dockerfile, so OS security patches are applied even when the base image lags behind.

**`.terraform/` accidentally committed to git**
- *Fix:* `git rm -r --cached`, plus `.gitignore` rules (`**/.terraform/*`, `*.tfstate`).

**OIDC: `Not authorized to perform sts:AssumeRoleWithWebIdentity`**
- *Cause:* GitHub now issues an immutable `sub` claim with owner and repo IDs (`repo:madimuk@156674890/devops-todo-app@1354639612:...`), while the trust policy expected the name-based `repo:madimuk/devops-todo-app:...`.
- *Fix:* read the real prefix with `gh api repos/<owner>/<repo>/actions/oidc/customization/sub` and use it in the trust policy.

**OIDC bootstrap: `AccessDenied` on `iam:CreateOpenIDConnectProvider`**
- *Cause:* the Terraform IAM user intentionally has no IAM permissions.
- *Fix:* a temporary inline policy scoped to the OIDC provider and `role/github-actions-*`, removed right after `apply` (IAM write access on roles is a privilege escalation path).

**Terraform: plan in CI wants to replace `aws_key_pair`, local plan shows no changes**
- *Cause:* `public_key` was read with `file()` from a local path; CI generated a throwaway key on the runner, so the inputs differed.
- *Fix:* pass the key as the `ssh_public_key` variable — `terraform.tfvars` locally, GitHub Variable `SSH_PUBLIC_KEY` → `TF_VAR_ssh_public_key` in CI.

**Ansible: playbook runs with `ok=1 changed=0`, role tasks are skipped**
- *Cause:* the tasks file was not at `roles/<role>/tasks/main.yml`; Ansible does not treat an empty role as an error.
- *Fix:* put tasks into `roles/docker/tasks/main.yml`; check with `ansible-playbook site.yml --list-tasks`.

**Ansible: `'vault_db_password' is undefined` while `vars.yml` is loaded**
- *Cause:* `group_vars/app/vault.yml` was never written — the `ansible-vault create` editor was closed without saving.
- *Fix:* recreate it with `ansible-vault create group_vars/app/vault.yml`; check with `ansible app -m debug -a "var=vault_db_password"`.

**Ansible: `Syntax error in template: unexpected '.'` in an ad-hoc command**
- *Cause:* Ansible renders arguments with Jinja2, so Docker's Go template `{{.Names}}` is parsed as Jinja.
- *Fix:* wrap it in `{% raw %}...{% endraw %}` or drop `--format`.

**ansible-lint: `Ansible CLI (2.21.6) and python module (2.16.3) versions do not match`**
- *Cause:* two Ansible installs — the CLI from pipx, while `ansible-lint` came from apt with its own old ansible-core.
- *Fix:* remove the apt packages and install the linter into the same pipx venv: `pipx inject --include-apps ansible ansible-lint`.

**ansible-lint: `var-naming[no-role-prefix]`**
- *Cause:* role defaults and `register` variables did not start with the role name (`db_name`, `prometheus_image`, `health`).
- *Fix:* rename to `app_*` / `monitoring_*`; a playbook run after the rename reported `changed=0`, proving the refactor did not change the rendered files.

## AWS cost control

- `t2.micro` instance, no NAT Gateway or ALB.
- Terraform syntax is debugged on LocalStack, Kubernetes runs on minikube instead of EKS.
- `terraform destroy` after every experiment; AWS Budgets alerts are enabled.

## Roadmap

- [x] Flask + PostgreSQL
- [x] Docker and Docker Compose
- [x] Terraform: LocalStack → AWS EC2 (eu-central-1)
- [x] CI/CD: GitHub Actions → ghcr.io
- [x] Monitoring: Prometheus + Grafana (local)
- [x] Kubernetes on minikube + NGINX Ingress
- [x] Terraform remote state: S3 + native state locking (`use_lockfile`)
- [x] OIDC for GitHub Actions → AWS instead of long-lived keys
- [x] Ansible: EC2 configuration and app deployment (roles `docker` and `app`, secrets in `ansible-vault`)
- [x] Ansible: monitoring role (Prometheus + Grafana + node_exporter on EC2)
- [x] `ansible-lint` in CI (production profile)
- [x] Trivy: image scanning in the pipeline
- [x] Dependabot: weekly updates for actions, pip and Docker
- [ ] SSH restricted to my IP, access via SSM Session Manager
- [ ] Helm chart for the application
