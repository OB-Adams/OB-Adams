# Ebenezer Obiri Adams

**Linux System Administration | Infrastructure Operations | Automation**

Computer Science graduate based in Accra, Ghana, focused on administering, securing and troubleshooting Linux systems. I build hands-on, multi-host labs that cover real operational tasks: identity and access management, network services, storage, monitoring, backups, incident investigation and recovery.

My work is documented with configuration, verification commands, failure tests and lessons learned—not just successful installations.

**Open to remote Linux System Administrator, Junior Systems Engineer, Infrastructure Support and Cloud Support roles**, including full-time and contract opportunities.

## Systems administration in practice

| Operational area | Hands-on work and evidence |
|---|---|
| **Linux server administration** | Ubuntu, Rocky Linux and CentOS Stream; SSH access, systemd services, package management, firewalld/UFW, SELinux, LVM and XFS. |
| **Identity and access** | Local user/group provisioning, least-privilege SSH, centralized LDAP/SSSD authentication, Kerberos tickets and per-host keytabs. |
| **Networking and services** | Authoritative and reverse DNS with BIND9, TCP/IP diagnosis, NGINX proxying, TLS/PKI and service exposure controls. |
| **Storage and recovery** | NFSv4, GlusterFS and CephFS; volume management, replication, failure drills, restore testing and fio benchmarks. |
| **Monitoring and incident response** | Prometheus, Grafana, Alertmanager, Loki, Alloy and journald; metrics, alert testing and documented troubleshooting. |
| **Automation** | Bash, Ansible, Git and GitHub Actions; reusable configuration, preflight checks, dry runs and CI linting. |

## Featured projects

These repositories show how I approach system operations: document the baseline, configure the service, verify it, induce controlled failures and record recovery.

| Project | What it demonstrates |
|---|---|
| **[K3s Kubernetes Infrastructure Lab](https://github.com/OB-Adams/k3s-lab)** | Operated a four-node ARM64 cluster with a dedicated NFS server. Implemented persistent storage, networking and ingress, observability, security controls, automated maintenance and backup/recovery exercises. [Architecture and runbooks](https://github.com/OB-Adams/k3s-lab#readme). |
| **[Kerberized NFS and Centralized Identity](https://github.com/OB-Adams/kerberized-nfs-lab)** | Integrated 389 Directory Server, SSSD, MIT Kerberos and NFSv4 with `sec=krb5p`; tested user lifecycle, least privilege, authentication failures and directory recovery. |
| **[Ansible Observability Lab](https://github.com/OB-Adams/ansible-observability-lab)** | Automated metrics, centralized logs, dashboards and alerting across Ubuntu, Rocky Linux and CentOS. Includes non-root Ansible administration, configuration validation and CI checks. |
| **[Linux DNS Lab](https://github.com/OB-Adams/linux-dns-lab)** | Built BIND9 authoritative, reverse and forwarding DNS across Ubuntu and Rocky Linux, with firewall configuration and resolution troubleshooting. |
| **[GlusterFS Replicated Lab](https://github.com/OB-Adams/glusterfs-replicated-lab)** | Completed nine failure, recovery, expansion, TLS and monitoring drills; captured operational evidence and benchmarked a distributed-replicated volume. |
| **[CephFS Lab](https://github.com/OB-Adams/cephfs-replicated-lab)** | Operated a three-node Ceph cluster and compared failure recovery, security and performance against GlusterFS using the same lab environment. |

**Foundational administration scripts:** [server bootstrap and SSH hardening](https://github.com/OB-Adams/server-bootstrap) · [user provisioning](https://github.com/OB-Adams/user-provisioning-toolkit) · [backup and retention](https://github.com/OB-Adams/linux-backup-tool).

**Additional work:** [Linux LDAP](https://github.com/OB-Adams/linux-ldap-lab) · [Linux observability](https://github.com/OB-Adams/linux-observability-lab) · [Docker and NGINX load balancing](https://github.com/OB-Adams/docker-nginx-lb) · [kubeadm cluster (in progress)](https://github.com/OB-Adams/kubeadm-cluster-lab).

## How I troubleshoot

I focus on understanding the failure, not only restoring service:

1. **Establish system state:** check service health, logs, sockets, connectivity, mounts, resource usage and relevant security policy.
2. **Isolate the fault:** distinguish application, name resolution, authentication, network, storage and infrastructure failures.
3. **Recover safely:** validate prerequisites, minimize disruptive changes, preserve evidence and verify the outcome.
4. **Document and automate:** record the root cause, verification steps and preventive controls for the next occurrence.

The storage labs include quorum, split-brain, self-heal and disk-replacement drills. The identity and DNS labs record authorization, certificate and resolution failures. The Kubernetes work adds cross-node networking, persistent storage and recovery testing.

## Technical toolkit

`Linux` · `Bash` · `Ansible` · `systemd` · `SSH` · `SELinux` · `firewalld` · `LVM` · `XFS` · `DNS/BIND9` · `LDAP/SSSD` · `Kerberos` · `NFSv4` · `TLS/PKI` · `Prometheus` · `Grafana` · `Loki` · `Docker` · `Kubernetes/K3s` · `GitHub Actions`

## Background

- **BSc Computer Science**, Ghana Institute of Management and Public Administration (GIMPA), May 2026.
- **Oracle Cloud Infrastructure Architect Associate**, July 2025.
- **Information Technology Intern — WaterAid Ghana**, July–December 2025. Provided IT support to approximately 30 Accra office staff and remote regional teams, including work with Okta identity and access management.

## Contact

**Accra, Ghana** · [Email](mailto:ebenobiriadams@gmail.com)

I welcome conversations about remote Linux administration, systems support and infrastructure operations opportunities.
