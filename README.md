# aiops-ansible-deployer

Ansible automation for the online production installation of IBM Cloud Pak for AIOps 4.13.1 on Red Hat OpenShift. It follows the documented production installation procedure and supports multiple target clusters through a per-cluster inventory.

## Scope

Covered:

- Custom namespace with architecture node-selector annotation
- IBM entitlement pull secret
- Usage data collection (metrics processor) secret
- CatalogSources for Cloud Pak for AIOps and foundational services Cert Manager
- Optional IBM Cert Manager install
- `aiopsctl` storage benchmark and server precheck
- OperatorGroup and Subscription for `ibm-aiops-orchestrator`
- `Installation` custom resource (small/large, single-zone/multi-zone, optional modules)
- Optional EgressFirewall
- Console URL and admin credential retrieval

Not covered:

- OpenShift installation
- Storage provisioning (ODF, local storage operator, etc.)
- Air-gapped / offline installation (bastion host, CASE download, image mirroring)
- Custom certificate configuration
- Upgrades and uninstall

## Requirements

### Controller host

- Ansible core 2.14 or later
- Python 3 with the `kubernetes` module: `pip install kubernetes`
- Ansible collection: `ansible-galaxy collection install kubernetes.core`
- `oc` CLI
- `aiopsctl` v4.13.1 in `PATH` (needed for the benchmark and precheck steps)
- Network access to the cluster API and to `cp.icr.io` / `icr.io` from the cluster

### Cluster

- OpenShift version and sizing per the IBM 4.13.1 hardware requirements
- Storage classes for RWX (file) and RWO (block) that exist before the run
- Cluster-admin credentials
- A valid IBM entitlement key from https://myibm.ibm.com/products-services/containerlibrary

## Repository layout

```text
.
├── deploy_cp4aiops.yml            # Entry playbook
├── inventory/
│   ├── hosts.yml                  # One host entry per cluster
│   ├── group_vars/
│   │   └── aiops_clusters.yml     # Shared settings for all clusters
│   └── host_vars/
│       └── <cluster>.yml          # Per-cluster settings
└── roles/
    └── cp4aiops_prod_deploy/
        ├── defaults/main.yml      # Default variables
        ├── tasks/                 # main.yml and numbered task files
        └── templates/             # CatalogSource, Cert Manager, Subscription, CR, EgressFirewall
```

Adjust to match your actual paths if they differ.

## Inventory setup

### 1. Declare the cluster in `inventory/hosts.yml`

```yaml
all:
  children:
    aiops_clusters:
      hosts:
        son-of-hulk:
          ansible_connection: local
          ansible_python_interpreter: "{{ ansible_playbook_python }}"
```

### 2. Shared settings in `inventory/group_vars/aiops_clusters.yml`

```yaml
cp4aiops_size: large
cp4aiops_customer_env: production
cp4aiops_storage_class_rwx: ocs-storagecluster-cephfs
cp4aiops_storage_class_rwo: ocs-storagecluster-ceph-rbd
```

### 3. Per-cluster settings in `inventory/host_vars/<cluster>.yml`

```yaml
# Required
cp4aiops_kubeconfig: "{{ lookup('env','HOME') }}/.kube/son-of-hulk.config"
cp4aiops_expected_api: "https://api.son-of-hulk.example.com:6443"
cp4aiops_customer_name: "Your Company"
cp4aiops_customer_icn: "<your IBM Customer Number>"
cp4aiops_accept_license: true

# Optional overrides
cp4aiops_log_anomaly: true
cp4aiops_secure_tunnel: true
```

## Variable reference

| Variable | Default | Description |
|---|---|---|
| `cp4aiops_kubeconfig` | none (required) | Kubeconfig file for the target cluster |
| `cp4aiops_expected_api` | none (required) | API URL the kubeconfig must point to; the play aborts on mismatch |
| `cp4aiops_namespace` | `cp4aiops` | Install namespace (reserved OpenShift namespaces are rejected) |
| `cp4aiops_instance_name` | `ibm-cp-aiops` | Name of the `Installation` CR |
| `cp4aiops_size` | `large` | `small` or `large` |
| `cp4aiops_accept_license` | set explicitly | Must be `true` to proceed |
| `cp4aiops_node_arch` | `amd64` | `amd64` or `s390x` |
| `cp4aiops_topology_terminology` | `application` | `application` or `service` |
| `cp4aiops_log_anomaly` | `false` | `true` enables the extended deployment (log anomaly detection) |
| `cp4aiops_secure_tunnel` | `false` | Enables the `connection` module |
| `cp4aiops_install_mode` | `OwnNamespace` | `OwnNamespace` or `AllNamespaces` |
| `cp4aiops_multi_zone` | `false` | Multi-zone deployment; requires at least 3 entries in `cp4aiops_zones` |
| `cp4aiops_zones` | `[]` | Zone names, for example `["zone-a","zone-b","zone-c"]` |
| `cp4aiops_storage_class_rwx` | `ocs-storagecluster-cephfs` | RWX storage class |
| `cp4aiops_storage_class_rwo` | `ocs-storagecluster-ceph-rbd` | RWO block storage class |
| `ibm_entitlement_key` | env `IBM_ENTITLEMENT_KEY` | Entitlement key; can be set from Ansible Vault instead |
| `cp4aiops_catalog_name` | `ibm-aiops-catalog` | CatalogSource name |
| `cp4aiops_catalog_image` | pinned digest | Catalog image; matches the 4.13.1 build, so update it deliberately |
| `cp4aiops_usage_collection` | `true` | Usage data collection; set to `false` to opt out |
| `cp4aiops_customer_name` / `_icn` / `_env` | none / none / `production` | Telemetry identity (`trial`, `poc` or `production`) |
| `cp4aiops_run_storage_benchmark` | `true` | Run `aiopsctl benchmark storage` (about 8 minutes) |
| `cp4aiops_benchmark_node` | `""` | Optional node to run the benchmark on |
| `cp4aiops_run_server_precheck` | `true` | Run `aiopsctl server precheck` |
| `cp4aiops_install_cert_manager` | `true` | Set `false` if a Cert Manager already exists on the cluster |
| `cp4aiops_enable_egress_firewall` | `false` | Apply an EgressFirewall |
| `cp4aiops_egress_allowed_cidrs` / `_dns` | `[]` | Allowed destinations when the EgressFirewall is enabled |

## Usage

### 1. Authenticate to the target cluster

Log in with the same kubeconfig path you set in `cp4aiops_kubeconfig`. A plain `oc login` writes to your default kubeconfig, which the playbook does not read.

```bash
export KUBECONFIG=~/.kube/son-of-hulk.config
oc login --token=<token> --server=<api-url>
```

### 2. Set the entitlement key

```bash
read -rs -p "Enter IBM Entitlement Key: " IBM_ENTITLEMENT_KEY && export IBM_ENTITLEMENT_KEY && echo
```

To use Ansible Vault instead, set `ibm_entitlement_key: "{{ vault_ibm_entitlement_key }}"` in the cluster's `host_vars` and pass `--ask-vault-pass`.

### 3. Validate before installing

```bash
ansible-playbook -i inventory/hosts.yml deploy_cp4aiops.yml --syntax-check
ansible-playbook -i inventory/hosts.yml deploy_cp4aiops.yml -l <cluster> --tags prechecks
```

### 4. Run the installation

```bash
ansible-playbook -i inventory/hosts.yml deploy_cp4aiops.yml -l <cluster>
```

The play first verifies that the kubeconfig points at `cp4aiops_expected_api` and stops if it doesn't. The Installation CR wait is long (typically 60 to 90 minutes), so run it in `tmux` or `screen`.

## Execution flow

| Step | Task file | Action |
|---|---|---|
| Validate | `main.yml` | License accepted, namespace not reserved, enough zones for multi-zone |
| 1 | `01_prereqs_and_secrets.yml` | Namespace, entitlement pull secret, usage data secret |
| 2 | `02_catalogs_and_certmgr.yml` | CatalogSources, optional Cert Manager and wait |
| 3 | `03_precheck.yml` | Storage benchmark and server precheck |
| 4 | `04_operators_and_cr.yml` | OperatorGroup and Subscription, wait for CSV, apply CR, wait for `Running` |
| 5 | `05_post_install.yml` | Optional EgressFirewall, print console URL and admin credentials |

Tags: `cluster_prereqs` (catalogs and Cert Manager), `prechecks` (benchmark and precheck).

## Re-running and recovery

- The tasks use `state: present` and are safe to re-run.
- On repeat runs, set `cp4aiops_run_storage_benchmark: false` and `cp4aiops_run_server_precheck: false` to save about 10 minutes.
- If the CR wait times out, the install may still be progressing. Check the cluster before re-running:

```bash
oc get installation -n cp4aiops
oc get csv -n cp4aiops
oc get pods -n cp4aiops | grep -v -E 'Running|Completed'
```

## Security notes

- The entitlement key is read from the environment or Vault and the secret-handling tasks use `no_log`. Don't commit keys to `group_vars` or `host_vars`.
- The final task prints the admin credentials to the console. Restrict access to the run output and CI logs, and rotate the password after first login.
- Keep kubeconfig files out of the repository.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Guard task fails with an API mismatch | `KUBECONFIG` or `cp4aiops_kubeconfig` points at a different cluster than `cp4aiops_expected_api` |
| `aiopsctl: command not found` | Install `aiopsctl` v4.13.1 and add it to `PATH` |
| CSV wait times out | CatalogSource not READY, wrong `sourceNamespace`, or the entitlement key is invalid |
| Cert Manager wait fails | An existing Cert Manager conflicts; set `cp4aiops_install_cert_manager: false` |
| CR stuck before `Running` | Check storage class names and capacity, pod events, and pull-secret errors |
| Multi-zone assert fails | Provide at least 3 entries in `cp4aiops_zones` |

## License and disclaimer

This project is not an official IBM product. Use of Cloud Pak for AIOps requires a valid IBM entitlement and acceptance of the product license. Always check the IBM documentation for 4.13.1 for changes to the supported procedure.



