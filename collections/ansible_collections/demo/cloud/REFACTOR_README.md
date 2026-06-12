# AWS consolidation refactor guide

This document is for **committers** reviewing this change set, **developers** migrating from the old `aws_demos` and `aws.infrastructure_config_demos` codebases, and **contributors** adding Azure or GCP support to `demo.cloud`.

For day-to-day architecture, see [`README.md`](README.md). This file covers the AWS consolidation history and a brief guide for extending the collection to Azure or GCP.

## Summary

- Consolidated two external GitHub repositories into the product-demos `demo.cloud` collection.
- Removed AAP projects **Ansible Cloud Content Lab - AWS**, **Ansible Cloud AWS Demos**, and execution environment **Cloud Services Execution Environment**.
- All cloud AAP job templates now use `project: Ansible Product Demos` and repo-root `cloud/*.yml` playbooks that delegate to `demo.cloud.*` roles.
- Approximately 90 files changed (~3,700 lines added, ~360 removed): roles, templates, reports, networking, and AAP config.
- AAP survey variables, workflow node names, and operator-facing variable contracts are preserved.

## Motivation

Product-demos previously depended on two external SCM projects for AWS VM provisioning, networking labs, and cloud reporting. This refactor eliminates those dependencies by inlining the content into [`demo.cloud`](.), organizes AWS logic under provider-prefixed roles, and reserves `azure/` and `gcp/` layout for future multi-cloud work.

## External dependencies removed

| Removed AAP project | Former SCM URL |
|---|---|
| Ansible Cloud Content Lab - AWS | `https://github.com/ansible-content-lab/aws.infrastructure_config_demos.git` |
| Ansible Cloud AWS Demos | `https://github.com/ansible-cloud/aws_demos.git` |

Also removed from [`common/setup.yml`](../../../../common/setup.yml):

- **Cloud Services Execution Environment** (`quay.io/scottharwell/cloud-ee:latest`)

## AAP job template changes

Job template **names** are unchanged. Workflows (for example **Deploy Cloud Stack in AWS** in [`cloud/setup.yml`](../../../../cloud/setup.yml)) reference template names, not playbook paths.

| Job template | Before project | Before playbook | After project | After playbook |
|---|---|---|---|---|
| Cloud \| AWS \| Create VM | Ansible Cloud Content Lab - AWS | `playbooks/create_vm.yml` | Ansible Product Demos | `cloud/create_vm.yml` |
| Cloud \| AWS \| Delete VM | Ansible Cloud Content Lab - AWS | `playbooks/delete_inventory_vm.yml` | Ansible Product Demos | `cloud/delete_inventory_vm.yml` |
| Cloud \| AWS \| Create Peer Infrastructure | Ansible Cloud Content Lab - AWS | `playbooks/create_peer_network.yml` | Ansible Product Demos | `cloud/create_peer_network.yml` |
| Cloud \| AWS \| Delete Peer Infrastructure | Ansible Cloud Content Lab - AWS | `playbooks/delete_peer_network.yml` | Ansible Product Demos | `cloud/delete_peer_network.yml` |
| Cloud \| AWS \| Create Transit Infrastructure | Ansible Cloud Content Lab - AWS | `playbooks/create_transit_network.yml` | Ansible Product Demos | `cloud/create_transit_network.yml` |
| Cloud \| AWS \| Delete Transit Infrastructure | Ansible Cloud Content Lab - AWS | `playbooks/delete_transit_network.yml` | Ansible Product Demos | `cloud/delete_transit_network.yml` |
| Cloud \| AWS \| VPC Report | Ansible Cloud AWS Demos | `playbooks/cloud_report.yml` | Ansible Product Demos | `cloud/cloud_report.yml` |
| Cloud \| AWS \| Tags Report | Ansible Cloud Content Lab - AWS | `playbooks/create_reports.yml` | Ansible Product Demos | `cloud/create_reports.yml` |
| Cloud \| AWS \| Create VPC | Ansible Product Demos | `cloud/create_vpc.yml` | Ansible Product Demos | `cloud/create_vpc.yml` (refactored internally) |
| Cloud \| AWS \| Create Keypair | Ansible Product Demos | `cloud/aws_key.yml` | Ansible Product Demos | `cloud/aws_key.yml` (refactored internally) |
| Cloud \| AWS \| Resize EC2 | Ansible Product Demos | `cloud/resize_ec2.yml` | Ansible Product Demos | `cloud/resize_ec2.yml` |
| Cloud \| AWS \| Snapshot EC2 | Ansible Product Demos | `cloud/snapshot_ec2.yml` | Ansible Product Demos | `cloud/snapshot_ec2.yml` |
| Cloud \| AWS \| Restore EC2 from Snapshot | Ansible Product Demos | `cloud/restore_ec2.yml` | Ansible Product Demos | `cloud/restore_ec2.yml` |
| Cloud \| AWS \| Display EC2 Stats | Ansible Product Demos | `cloud/display-ec2-stats.yml` | Ansible Product Demos | `cloud/display-ec2-stats.yml` (refactored internally) |

**Extra variable change:** Tags Report job template in [`cloud/setup.yml`](../../../../cloud/setup.yml) uses `reports_type: tags` instead of `aws_report: tags`.

**VPC Report:** no longer pins `execution_environment: Cloud Services Execution Environment`; uses the organization default EE.

## Architecture change

```mermaid
flowchart TB
  subgraph aapLayer [RepoRoot_cloud]
    CloudPlaybooks["cloud/*.yml"]
    Blueprints["cloud/blueprints/"]
    SetupYml["cloud/setup.yml"]
  end
  subgraph collectionLayer [demo.cloud_collection]
    ProviderDirs["aws/ azure/ gcp/"]
    RolesDir["roles/aws*"]
    CollPlaybooks["playbooks/aws/"]
  end
  CloudPlaybooks -->|"include_role"| RolesDir
  CloudPlaybooks --> Blueprints
  CollPlaybooks --> RolesDir
  ProviderDirs -.->|"docs and reserved layout"| RolesDir
```

Repo-root `cloud/*.yml` playbooks are AAP entry points. All reusable task logic lives in `demo.cloud` collection roles under `roles/aws*`.

## Role and FQCN migration

If you worked with the external repositories, use this mapping:

| Old reference | New FQCN / location |
|---|---|
| `lab.aws_infrastructure_config_demos.create_vm` | `demo.cloud.aws` (`tasks_from: create_vm`) |
| `lab.aws_infrastructure_config_demos.reports` | `demo.cloud.aws_reports` (`reports_type: vpc` or `tags`) |
| `lab.aws_infrastructure_config_demos.manage_direct_peered_networks` | `demo.cloud.aws_network` (`network_mode: direct`, `network_operation: create` or `delete`) |
| `lab.aws_infrastructure_config_demos.manage_transit_peered_networks` | `demo.cloud.aws_network` (`network_mode: transit`, `network_operation: create` or `delete`) |
| `lab.aws_infrastructure_config_demos.mesh_demo` | `demo.cloud.aws_mesh` |
| aws_demos `roles/retrieve_info`, `template`, `build_report_s3`, `build_report_tags` | Merged into `demo.cloud.aws_reports` |
| aws_demos info playbooks | `demo.cloud.aws_info` (`info_scope`) |
| aws_demos `aws_ssm.yml`, `aws_ssm_assume.yml` | `demo.cloud.aws_ssm` (`ssm_mode`) |
| EC2 tag `ansible-collection: lab.aws_infrastructure_config_demos` | `ansible-collection: demo.cloud` |

**Consolidation:** 14+ external roles were merged into six AWS roles (`aws`, `aws_reports`, `aws_network`, `aws_info`, `aws_ssm`, `aws_mesh`) plus `azure` and `gcp` stub roles.

## Playbook refactor pattern

**Before** (external `aws.infrastructure_config_demos`):

```yaml
# playbooks/create_vm.yml in external repo
- ansible.builtin.include_role:
    name: lab.aws_infrastructure_config_demos.create_vm
```

**After** ([`cloud/create_vm.yml`](../../../../cloud/create_vm.yml) in product-demos):

```yaml
vars_files:
  - "blueprints/{{ vm_blueprint }}.yml"
tasks:
  - ansible.builtin.include_role:
      name: demo.cloud.aws
      tasks_from: create_vm
```

### New repo-root playbooks

- `cloud/create_vm.yml`
- `cloud/delete_inventory_vm.yml`
- `cloud/cloud_report.yml`
- `cloud/create_reports.yml`
- `cloud/create_peer_network.yml`
- `cloud/delete_peer_network.yml`
- `cloud/create_transit_network.yml`
- `cloud/delete_transit_network.yml`
- `cloud/vars/main.yml`

### Refactored playbooks (same AAP path, thin wrappers now)

- `cloud/create_vpc.yml` — calls `demo.cloud.aws` / `create_vpc`
- `cloud/aws_key.yml` — calls `demo.cloud.aws` / `create_keypair`
- `cloud/display-ec2-stats.yml` — calls `demo.cloud.aws` / `display_ec2_stats`

Existing wrappers unchanged in pattern: `cloud/snapshot_ec2.yml`, `cloud/restore_ec2.yml`, `cloud/resize_ec2.yml`.

## Blueprint and variable changes

- [`cloud/blueprints/*.yml`](../../../../cloud/blueprints/) now include both `aws_*` and `create_vm_*` variable keys.
- AAP survey variable names are **unchanged** (`create_vm_vm_name`, `vm_blueprint`, `create_vm_aws_region`, etc.).
- Workflow defaults (`aws-test-subnet`, `aws-test-sg`, `aws-test-key`) are **unchanged**.

## Execution environment changes

Added to [`execution_environments/requirements.yml`](../../../../execution_environments/requirements.yml):

```yaml
- name: community.aws
  version: ">=6.3.0"
```

Required for S3 website/sync (`aws_reports`), VPC peering, and Transit Gateway tasks (`aws_network`).

**Related change in working tree:** `execution_environments/apd-ee-25.yml` was replaced with `apd-ee-26.yml` (AAP 2.6 base image). Confirm whether that EE bump belongs in the same commit or a follow-up PR.

## What was ported vs. not wired to AAP

### Ported and AAP-wired

All job templates that previously pointed at external repositories (VM create/delete, peer/transit networking, VPC and tags reports).

### Ported, collection-only (not AAP job templates)

| Collection playbook (FQCN) | Source |
|---|---|
| `demo.cloud.aws.labs.ssm` | aws_demos `aws_ssm.yml` |
| `demo.cloud.aws.labs.info_combined` | aws_demos info playbooks |
| `demo.cloud.aws.training.create_vpc` | 1dRHEL VPC step (sample) |
| `demo.cloud.aws.optional.create_mesh_demo_infra` | infrastructure_config `mesh_demo` |

### Not fully ported as standalone playbooks

Remaining aws_demos content (full 1dRHEL workflow, `lab2-patching`, `lab3-challenge2`, standalone info playbooks, etc.) was largely absorbed into collection roles but not recreated as one-to-one collection playbooks. Add new playbooks under `playbooks/aws/` or call roles directly if you need equivalent entry points.

### Skipped

`aws_demos/collections/demo/patching` — identical content already exists as [`demo.patching`](../../patching/) in product-demos.

## Guide: adding Azure or GCP contributions

Stay inside **`demo.cloud`** and copy the AWS pattern: repo-root AAP playbooks, implementation in collection roles, optional labs under `playbooks/`. Roles must live under `roles/{name}/`; `azure/` and `gcp/` bundle directories are for docs only.

| What | Azure / GCP pattern | AWS reference |
|---|---|---|
| Implementation | `roles/azure/`, `roles/gcp_*` | [`roles/aws/`](roles/aws/) |
| Labs | `playbooks/azure/labs/` | `playbooks/aws/labs/` |
| AAP entry | `cloud/azure/create_vm.yml` (recommended) | [`cloud/create_vm.yml`](../../../../cloud/create_vm.yml) |
| AAP jobs | [`cloud/setup.yml`](../../../../cloud/setup.yml) | existing AWS entries |
| Blueprints | extend [`cloud/blueprints/`](../../../../cloud/blueprints/) (`az_*` in [`windows.yml`](../../../../cloud/blueprints/windows.yml)) | same dir |

**Checklist** (adapt `azure` / `gcp` and collection deps as needed):

1. Add EE/collection deps (`azure.azcollection` or `google.cloud`) in [`galaxy.yml`](galaxy.yml) and [`execution_environments/requirements.yml`](../../../../execution_environments/requirements.yml).
2. Replace stub roles [`roles/azure/`](roles/azure/) / [`roles/gcp/`](roles/gcp/) with `tasks_from` task files (same style as `demo.cloud.aws`).
3. Add collection playbooks under `playbooks/azure/` or `playbooks/gcp/`.
4. Add a thin repo-root playbook and job template in `cloud/setup.yml` (`project: Ansible Product Demos`).
5. Wire inventory and credentials in [`common/setup.yml`](../../../../common/setup.yml) if needed.
6. Rebuild EE, syntax-check, update [`README.md`](README.md) and [`cloud/README.md`](../../../../cloud/README.md).

Example thin wrapper (`cloud/azure/create_vm.yml`):

```yaml
- hosts: localhost
  gather_facts: false
  vars_files:
    - "blueprints/{{ vm_blueprint }}.yml"
  tasks:
    - ansible.builtin.include_role:
        name: demo.cloud.azure
        tasks_from: create_vm
```

Use job names like `Cloud | Azure | Create VM`; workflows reference **template names**, not playbook paths. Stubs today: `demo.cloud.azure`, `demo.cloud.gcp`, and empty `playbooks/azure/` and `playbooks/gcp/`. For full conventions, see [`README.md` — Extending to Azure or GCP](README.md#extending-to-azure-or-gcp).

## Documentation added or updated

| File | Purpose |
|---|---|
| [`README.md`](README.md) | Developer architecture guide |
| [`REFACTOR_README.md`](REFACTOR_README.md) | This migration guide |
| [`aws/README.md`](aws/README.md), [`azure/README.md`](azure/README.md), [`gcp/README.md`](gcp/README.md) | Provider bundle pointers |
| [`cloud/README.md`](../../../../cloud/README.md) | Operator AAP guide |
| [`galaxy.yml`](galaxy.yml), [`meta/runtime.yml`](meta/runtime.yml) | Collection metadata |
