# Hybrid Platform

A hybrid homelab + AWS platform (Working to expand on multi cloud on separate repo) built to production standards.

This is a repo solely used for my own learning and development with Cloud systems,IaC, CI/CD and scripting.

# Stack Used

This is separated by area and tools, improvements will come with future commits.

| Infrastructure as Code | Terraform (Proxmox + AWS) |
| Configuration | Ansible |
| Networking | OPNsense, VLANs, DNS, HAProxy, WireGuard |
| Observability | Prometheus, Alertmanager, Grafana, Loki |
| Containers | Docker, Kubernetes (k3s), Helm |
| CI/CD | GitHub Actions, Argo CD |


# Repo Layout for those who need it

Truthfully the order at the moment is purely by step I personally follow, so may not comply to what others may be used to.

| `infra/` | Terraform modules and environments |
| `config/` | Ansible roles and playbooks |
| `network/` | Network configs and troubleshooting write-ups |
| `observability/` | Monitoring, alerting, dashboards, runbooks |
| `app/` | Application source |
| `deploy/` | Helm charts and GitOps manifests |
| `docs/` | Architecture diagrams and decision records |

# Current Status?

Well in all honesty I've spent most time working on single tools in separate environments to ensure I could start spinning up infrastructure easily and configure my own templates.

So for updates just check the commit history and PR's I'll try to keep it nice and short..no promises though.
