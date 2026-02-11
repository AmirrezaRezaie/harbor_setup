# Harbor Setup (Ansible)

Production-oriented Harbor deployment with Ansible, using PostgreSQL for the database and MinIO (S3) for object storage.

## What this repo includes
- Ansible playbook to install Harbor via the official installer.
- Optional containerized PostgreSQL and MinIO for quick production-like setup.

## Prereqs
- Linux hosts (Debian/Ubuntu or RHEL family).
- SSH access with sudo.
- Docker Engine + Docker Compose plugin (or let Ansible install them).
- Ansible 2.14+ on the control machine.

## Quick start
1. Install required Ansible collections:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

2. Update inventory:
- `inventory/hosts.ini`

3. Update variables:
- `group_vars/all.yml`
  - `harbor_hostname`, `harbor_admin_password`
  - TLS cert paths (`harbor_tls_cert`, `harbor_tls_key`) or set `harbor_enable_https: false`
  - DB settings (`harbor_db_*`)
  - S3 settings (`harbor_s3_*`)

4. Run:

```bash
ansible-playbook site.yml
```

## Notes
- Set `postgres_enabled: false` if you provide an external PostgreSQL server.
- Set `minio_enabled: false` if you provide an external S3-compatible storage.
- Pin `minio_image` and `postgres_image` to known-good tags for production.
