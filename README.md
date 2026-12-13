# Ebenezer Obiri Adams

**Linux systems administration · Cloud infrastructure · Infrastructure automation**

Computer Science graduate based in Accra, Ghana. I build, secure, automate and troubleshoot multi-host Linux infrastructure in hands-on labs. My projects emphasize reproducible deployments, measured failure behavior, recovery procedures and documented engineering trade-offs.

Open to remote full-time and contract opportunities in Linux administration, cloud support, infrastructure engineering and DevOps.

## Featured infrastructure projects

| Project | Selected lab results |
| --- | --- |
| [Kerberized NFS](https://github.com/OB-Adams/kerberized-nfs-lab) | Integrated 389 Directory Server, MIT Kerberos, SSSD and encrypted NFSv4 across three hosts. Replaced shared LDAP bind credentials with per-host keytabs; tested backups, restoration and access controls. |
| [GlusterFS](https://github.com/OB-Adams/glusterfs-replicated-lab) | Completed nine resilience, recovery and security drills. Reduced worst-case client write stalls by 81% (70.3 s to 13.2 s) through timeout tuning. |
| [CephFS](https://github.com/OB-Adams/cephfs-replicated-lab) | Deployed three monitors, two MDS daemons and six OSDs across three nodes. Rebuilt lost OSD data 14 s after marking it out; verified msgr2 encryption and cephx access controls. |
| [Ansible observability](https://github.com/OB-Adams/ansible-observability-lab) | Built reusable roles for metrics, logs and alerting across Ubuntu, Rocky Linux and CentOS, with checksum verification, configuration validation, Vault and production-profile lint checks in CI. |
| [Docker and NGINX](https://github.com/OB-Adams/docker-nginx-lb) | Configured HTTPS reverse proxying and least-connections load balancing across three application replicas, with GitHub Actions image builds and publishing. |

The [CephFS and GlusterFS comparison](https://github.com/OB-Adams/cephfs-replicated-lab/blob/main/docs/comparison.md) documents measured recovery and performance trade-offs on the same lab hardware. Results are specific to the test environment, not production guarantees.

Additional labs: [LDAP authentication](https://github.com/OB-Adams/linux-ldap-lab) · [BIND9 DNS](https://github.com/OB-Adams/linux-dns-lab) · [Linux observability](https://github.com/OB-Adams/linux-observability-lab).

## Technical skills

| Area | Technologies |
| --- | --- |
| Linux | Rocky Linux, CentOS Stream, Ubuntu, systemd, LVM, XFS, SELinux, firewalld |
| Automation | Ansible, Bash, Jinja2, Git, GitHub Actions |
| Cloud and containers | AWS EC2, IAM, SSM, OCI, Docker, Docker Compose, Kubernetes, k3s |
| Storage | Ceph, GlusterFS, NFSv4, fio |
| Identity and security | MIT Kerberos, 389 Directory Server, LDAP, SSSD, TLS/PKI |
| Networking | TCP/IP, BIND9, NGINX, tcpdump |
| Observability | Prometheus, Grafana, Loki, Alloy, Alertmanager |

## Currently working on

- Multi-node ARM64 k3s infrastructure on CentOS Stream (local lab; documentation not yet published).
- GlusterFS and CephFS automation: playbooks and CI checks are in place; live deployment validation remains in progress.

## Education and certification

- BSc Computer Science — GIMPA, 2026
- Oracle Cloud Infrastructure Architect Associate — 2025

## Contact

Accra, Ghana · [Email](mailto:ebenobiriadams@gmail.com)
