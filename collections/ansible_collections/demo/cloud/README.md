# demo.cloud collection

Reusable multi-cloud infrastructure roles for [Ansible Product Demos](https://github.com/ansible/product-demos).

This collection holds the **implementation** of cloud automation (tasks, templates, reports, networking). It does **not** define AAP job templates or workflows — those live in repo-root [`cloud/setup.yml`](../../../../cloud/setup.yml) and [`common/setup.yml`](../../../../common/setup.yml).

## Architecture

Cloud demos use three layers. AAP job templates call thin playbooks at the repo root; those playbooks delegate to roles in this collection.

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

| Layer | Path | Who uses it | Purpose |
|---|---|---|---|
| AAP entry | `product-demos/cloud/*.yml` | Controller job templates | Thin wrappers; stable paths for surveys and workflows |
| Blueprints | `product-demos/cloud/blueprints/` | AAP Create VM job | Per-OS AMI and instance size vars (`aws_*` and `create_vm_*`) |
| Collection roles | `demo/cloud/roles/aws*` | Playbooks via `include_role` | All reusable task logic |
| Collection playbooks | `demo/cloud/playbooks/aws/` | Local CLI / training | Labs and optional demos not wired to AAP |
| Provider dirs | `demo/cloud/aws/` etc. | Developers | Documentation and reserved provider namespace |

For operator-focused documentation (job list, post-setup, workflows), see [`cloud/README.md`](../../../../cloud/README.md).

## Why `aws/` and `roles/aws` both exist

Ansible discovers collection roles only at `{collection}/roles/{role_name}/`. Nesting roles under `aws/roles/` does not produce valid FQCNs in a standard collection.

Because of that constraint, provider organization is split:

| Location | Purpose |
|---|---|
| **`roles/aws*`** | Executable Ansible roles (runtime). Referenced by FQCN, e.g. `demo.cloud.aws`. |
| **`aws/`** | Provider bundle directory — documentation, reserved layout, symmetry with `azure/` and `gcp/`. Not the role root. |
| **`playbooks/aws/`** | Collection playbooks namespaced by provider, e.g. FQCN `demo.cloud.aws.labs.ssm`. |

The main role is named `aws` (not `aws_vm`) because `demo.cloud.aws` existed before consolidation. Additional AWS roles use an `aws_` prefix (`aws_reports`, `aws_network`, etc.) to group them by provider while keeping unique role names at the collection level.

### Directory layout

```
demo/cloud/
├── README.md              # this file
├── galaxy.yml
├── aws/                   # provider namespace (docs; not role root)
├── azure/                 # reserved stub
├── gcp/                   # reserved stub
├── playbooks/
│   ├── aws/               # training/, labs/, optional/
│   ├── azure/
│   └── gcp/
└── roles/                 # Ansible-required role location
    ├── aws/               # FQCN: demo.cloud.aws
    ├── aws_reports/
    ├── aws_network/
    ├── aws_info/
    ├── aws_ssm/
    ├── aws_mesh/
    ├── azure/             # stub role
    └── gcp/               # stub role
```

Role-specific templates and static files live inside each role (e.g. `roles/aws/templates/`, `roles/aws_reports/files/`).

## Roles reference

| Role (FQCN) | Purpose | When to extend here |
|---|---|---|
| `demo.cloud.aws` | EC2 VM lifecycle, VPC, keypair, snapshot/restore/resize | New EC2, VPC, or keypair behavior |
| `demo.cloud.aws_reports` | S3 HTML reports (`reports_type`: `vpc` or `tags`) | New report types or templates |
| `demo.cloud.aws_network` | VPC peering and transit gateway demos | New networking modes (`network_mode` / `network_operation`) |
| `demo.cloud.aws_info` | AWS resource discovery and display | New info queries (`info_scope`) |
| `demo.cloud.aws_ssm` | Systems Manager connection demos | SSM or assume-role patterns |
| `demo.cloud.aws_mesh` | Automation mesh demo infrastructure | Mesh demo infra only |
| `demo.cloud.azure` | Stub — not implemented | Replace when adding Azure |
| `demo.cloud.gcp` | Stub — not implemented | Replace when adding GCP |

### Task-file pattern

`demo.cloud.aws` does not use `tasks/main.yml`. Playbooks call specific task files with `tasks_from`:

```yaml
- ansible.builtin.include_role:
    name: demo.cloud.aws
    tasks_from: create_vm
```

Task files live under [`roles/aws/tasks/`](roles/aws/tasks/). See [`roles/aws/tasks/create_vm.yml`](roles/aws/tasks/create_vm.yml) for the Create VM implementation.

## How AAP playbooks call this collection

Repo-root playbooks in [`cloud/`](../../../../cloud/) are thin wrappers. Example from [`cloud/create_vm.yml`](../../../../cloud/create_vm.yml):

```yaml
- name: Create AWS VM
  hosts: localhost
  gather_facts: false
  vars_files:
    - "blueprints/{{ vm_blueprint }}.yml"
  tasks:
    - ansible.builtin.include_role:
        name: demo.cloud.aws
        tasks_from: create_vm
```

Networking playbooks may call multiple roles — for example `demo.cloud.aws_network` for infrastructure and `demo.cloud.aws` with `tasks_from: configure_dmz_ssh` for bastion SSH setup.

Report playbooks set a role variable then include the role:

```yaml
vars:
  reports_type: vpc   # or tags
tasks:
  - ansible.builtin.include_role:
      name: demo.cloud.aws_reports
```

## Running playbooks locally

From the product-demos repo root:

```bash
# AAP-wired playbooks (same paths Controller uses)
ansible-playbook cloud/create_vm.yml -e vm_blueprint=rhel9 ...

# Collection lab and training playbooks
ansible-playbook demo.cloud.aws.labs.ssm
ansible-playbook demo.cloud.aws.training.create_vpc
```

The repo-root [`ansible.cfg`](../../../../ansible.cfg) sets `collections_path=./collections` so in-tree collections resolve during local runs.

## Adding new functionality

| Task | Where to change |
|---|---|
| New AAP job for AWS | Add thin playbook in `cloud/` + job template in `cloud/setup.yml` or `common/setup.yml` |
| New EC2/VPC/VM behavior | Add task file under `roles/aws/tasks/`; call via `tasks_from` |
| New report type | Extend `roles/aws_reports/` (add task file; select via `reports_type`) |
| New networking pattern | Extend `roles/aws_network/` (`network_mode` / `network_operation`) |
| New lab or training playbook | Add under `playbooks/aws/labs/` or `playbooks/aws/training/` |
| New OS blueprint | Add file under `cloud/blueprints/` with both `aws_*` and `create_vm_*` keys |
| Future Azure support | Implement `roles/azure_*`, add `playbooks/azure/`, populate `azure/` bundle |

## Extending to Azure or GCP

Stub provider directories and roles exist today. To add a new cloud provider:

1. Replace the stub role (`demo.cloud.azure` or `demo.cloud.gcp`) with real task logic.
2. Add provider-prefixed roles under `roles/` (e.g. `roles/azure_vm/`).
3. Add collection playbooks under `playbooks/azure/` or `playbooks/gcp/`.
4. Optionally add repo-root `cloud/azure/*.yml` playbooks and wire AAP job templates when ready.
5. Add collection dependencies to [`galaxy.yml`](galaxy.yml) and [`execution_environments/requirements.yml`](../../../../execution_environments/requirements.yml); rebuild the Product Demos execution environment.

Follow the same three-layer pattern used for AWS: AAP entry playbooks at repo root, implementation in collection roles.

## Dependencies

Declared in [`galaxy.yml`](galaxy.yml):

- `amazon.aws` >= 6.5.0
- `community.aws` >= 6.3.0

Rebuild the Product Demos execution environment after changing collection dependencies.

## Related documentation

| Document | Audience |
|---|---|
| [`REFACTOR_README.md`](REFACTOR_README.md) | Committers and migrators — consolidation summary and old-to-new mapping |
| [`cloud/README.md`](../../../../cloud/README.md) | Operators — AAP jobs, inventory, post-setup, workflows |
| [`aws/README.md`](aws/README.md) | AWS provider bundle pointer |
| [`azure/README.md`](azure/README.md) | Azure stub (reserved) |
| [`gcp/README.md`](gcp/README.md) | GCP stub (reserved) |

See [`REFACTOR_README.md`](REFACTOR_README.md) for the full consolidation and migration guide.
