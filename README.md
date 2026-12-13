## Sai Kolanupaka

**Cloud and platform engineer.** I run OpenStack, Azure Operator Nexus, Azure and the Kubernetes
on top of them, and I build the automation that makes maintenance and migrations safe to run on
live estates. Most recently I designed and built **iactranslate**, which turns an infrastructure
inventory into reviewed Infrastructure-as-Code and moves the servers to AWS, Azure or Google
Cloud.

<!-- Add a contact line here, e.g. · **Contact:** [LinkedIn](https://www.linkedin.com/in/<your-profile>) -->
**Looking for:** Cloud / Platform / SRE / Cloud Migration roles

### Start here

| | |
|---|---|
| 🧭 [iactranslate showcase](https://github.com/Kolanupaka92/iactranslate-showcase) | Architecture, real migration results, case study |
| 🛠️ [cloud-automation-scripts](https://github.com/Kolanupaka92/cloud-automation-scripts) | Day-to-day tooling for OpenStack, Azure Operator Nexus, Azure, Kubernetes, GPU nodes and HPC fabric |
| 📘 [Runbooks](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/runbooks/README.md) and [troubleshooting](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/troubleshooting/README.md) | How I run changes and debug production issues |
| 💻 [Code samples](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/README.md) | Real Bash, Python, tests and CI from the private codebase, including the playbook for each of the three migrations above |

### Results on real cloud accounts

- **AWS → Google Cloud:** 3 servers (Linux and Windows), every phase unattended in **56 minutes**;
  load balancer answered 30 of 30; servers adopted into OpenTofu with no replacements.
- **Google Cloud → Azure:** RHEL 9 and Windows Server 2022 in one run, cut over in **13 minutes**,
  load balancer 10 of 10; both clouds cleaned up.
- **Google Cloud → AWS MGN:** 2 servers to ready-for-test in about an hour; full cleanup in
  **2 minutes**.

### Skills, with the evidence

| Area | What I do | Evidence |
|---|---|---|
| **OpenStack** | Capacity, drain and decommission, upgrade pre-flight, NUMA audit, Nova/libvirt reconciliation | [compute_node_drain.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/python/compute_node_drain.py) · [upgrade_preflight.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/python/upgrade_preflight.py) · [numa_topology_audit.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/python/numa_topology_audit.py) |
| **Azure Operator Nexus** | Bare-metal lifecycle, runtime upgrades, certificate and credential health and rotation, quarterly maintenance windows, fleet health in KQL and workbooks | [nexus_bmm_maintenance.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/operator-nexus/python/nexus_bmm_maintenance.py) · [quarterly maintenance](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/operator-nexus/ansible/nexus_quarterly_maintenance.yml) · [KQL](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/operator-nexus/kql/bmm_health_signals.kql) · [nexus_runtime_upgrade.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/operator-nexus/python/nexus_runtime_upgrade.py) · [nexus_cert_check.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/operator-nexus/python/nexus_cert_check.py) |
| **Azure** | Azure Migrate end to end, AKS upgrades and health, NSG audit, rightsizing, cost cleanup | [Azure migration case study](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/case-studies/azure-linux-windows.md) · [MOP](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/runbooks/mop-azure-migrate.md) · [aks_nodepool_upgrade.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/ansible/aks_nodepool_upgrade.yml) |
| **AWS** | Application Migration Service, IAM for migrations, landing zones | [MGN runbook](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/runbooks/mop-aws-mgn.md) · [AWS troubleshooting](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/troubleshooting/README.md#aws-01-mgn-stays-account-not-initialized) · [MGN playbook](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/migration-playbooks/aws.sh) |
| **Google Cloud** | Migrate to VMs, Cloud Run, Cloud SQL, workload identity federation | [M2VM runbook](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/runbooks/mop-gcp-m2vm.md) · [API release MOP](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/runbooks/mop-api-release.md) · [M2VM playbook](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/migration-playbooks/gcp.sh) |
| **Kubernetes** | AKS, Nexus Kubernetes, OpenStack-Helm; Calico network policy; security audits of self-managed clusters | [calico_policy_audit.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/kubernetes/python/calico_policy_audit.py) · [calico_gnp_update.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/kubernetes/ansible/calico_gnp_update.yml) · [openstack_k8s_pods_health.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/ansible/openstack_k8s_pods_health.yml) · [k8s_security_audit.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/kubernetes/python/k8s_security_audit.py) |
| **GPU and HPC fabric** | GPU node health (Xid events, ECC, row remaps, throttling), NCCL bandwidth regression checks, InfiniBand and RoCE port health, a Prometheus exporter in Go | [gpu_health_check.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/gpu/python/gpu_health_check.py) · [nccl_bench_check.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/gpu/python/nccl_bench_check.py) · [ib_port_health.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/fabric/python/ib_port_health.py) · [gpu-health-exporter (Go)](https://github.com/Kolanupaka92/cloud-automation-scripts/tree/main/gpu/go/gpu-health-exporter) |
| **Infrastructure as Code** | Terraform / OpenTofu across 7 platforms, Pulumi, CloudFormation, Bicep, CDK; importing migrated servers into state | [Architecture](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/architecture.md) · [azure_resource_stack.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/ansible/azure_resource_stack.yml) |
| **Ansible and Puppet** | Maintenance, hardening, config drift, shared roles across platforms; a CIS-aligned Puppet baseline | [linux_hardening.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/ansible/linux_hardening.yml) · [config_drift_detect.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/ansible/config_drift_detect.yml) · [Puppet security_baseline](https://github.com/Kolanupaka92/cloud-automation-scripts/tree/main/puppet/modules/security_baseline) |
| **Python** | CLI tools, FastAPI services, security-sensitive code, pytest | [crypto.py](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/security/crypto.py) · [idempotency.py](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/api/idempotency.py) |
| **Bash** | Resumable, idempotent automation over cloud CLIs and REST APIs; health checks over SSH and PowerShell | [playbook framework](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/migration-playbooks/common.sh) · [AWS](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/migration-playbooks/aws.sh), [Google](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/migration-playbooks/gcp.sh) and [Azure](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/migration-playbooks/azure.sh) playbooks |
| **CI/CD and supply chain** | GitHub Actions, keyless cloud auth, image signing, security scanning (gitleaks, govulncheck, checkov, bandit, pip-audit) | [publish-image.yml](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/ci/publish-image.yml) · [delivery pipeline](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/architecture.md#7-delivery-pipeline) · [security.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/.github/workflows/security.yml) |
| **Security** | Encryption at rest, least privilege, audits, certificate rotation, hardening | [security_group_audit.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/python/security_group_audit.py) · [nsg_audit.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/python/nsg_audit.py) · [cert_rotation.yml](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/security/ansible/cert_rotation.yml) · [nexus_credential_rotate.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/azure/operator-nexus/python/nexus_credential_rotate.py) |
| **Observability** | Prometheus exporters in Python and Go, Azure Monitor workbooks, KQL | [prometheus_exporter.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/python/prometheus_exporter.py) · [gpu-health-exporter (Go)](https://github.com/Kolanupaka92/cloud-automation-scripts/tree/main/gpu/go/gpu-health-exporter) · [workbooks](https://github.com/Kolanupaka92/cloud-automation-scripts/tree/main/azure/operator-nexus/workbooks) |
| **Storage** | Ceph recovery throttling, Pure Storage upgrade pre-flight | [ceph_osd_throttle.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/storage/python/ceph_osd_throttle.py) · [pure_upgrade_preflight.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/storage/python/pure_upgrade_preflight.py) |
| **Migration** | VMware → OpenStack, cross-cloud moves with pre-migration health checks, migration waves in Airflow | [vmware_to_openstack_migrate.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/openstack/python/vmware_to_openstack_migrate.py) · [compute_migration_dag.py](https://github.com/Kolanupaka92/cloud-automation-scripts/blob/main/airflow/dags/compute_migration_dag.py) · [each migration from script to result](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/code-samples/README.md#follow-one-migration-from-design-to-proof) |
| **SRE practice** | Runbooks with rollback, root-cause analysis, safe-by-default tooling | [Runbooks](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/runbooks/README.md) · [17 troubleshooting cases](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/troubleshooting/README.md) |
| **Full stack** | FastAPI and Next.js platform; Node.js / Express and Expo app | [Platform design](https://github.com/Kolanupaka92/iactranslate-showcase/blob/main/architecture.md#6-platform-and-security) · [petclub-backend](https://github.com/Kolanupaka92/petclub-backend) |

### How I work

- **Safe to run at 2am.** Dry runs, pre-flight checks, resumable state, exit codes that mean
  something, and confirmation before anything destructive.
- **Check before you change.** A migration starts with health checks on the target and every
  source server (quota, sizes, disk, memory, network, failed services, pending restarts) and lists
  every failure before it touches anything.
- **Every change has a check and a rollback.**
- **Root cause, then prevention.** A fix is done when a test or a runbook stops it happening again.
- **Decisions written down.** 120+ architecture decision records on iactranslate.
