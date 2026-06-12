# Cloud Demos

AWS cloud provisioning and management demos for Ansible Automation Platform.

## For developers

Reusable automation logic lives in the [`demo.cloud` collection](../collections/ansible_collections/demo/cloud/README.md). That README explains the collection layout (`roles/aws*` vs `aws/` provider directories), how AAP playbooks delegate to roles, and how to add new AWS (or future Azure/GCP) functionality.

## Layout

| Path | Purpose |
|---|---|
| `*.yml` | AAP job template entry playbooks (thin wrappers) |
| [`blueprints/`](blueprints/) | VM sizing and AMI variables per OS blueprint |
| [`vars/main.yml`](vars/main.yml) | Shared vars for networking lab playbooks |
| [`setup.yml`](setup.yml) | AAP job templates and workflows (config-as-code) |

Collection training/lab playbooks use FQCN paths such as `demo.cloud.aws.labs.ssm` (see the collection README).

## AAP Jobs

| Playbook | Description |
|---|---|
| [`create_vpc.yml`](create_vpc.yml) | Create VPC, subnet, security group, IGW, route table |
| [`aws_key.yml`](aws_key.yml) | Create EC2 keypair |
| [`create_vm.yml`](create_vm.yml) | Create EC2 instance from a [blueprint](blueprints/) |
| [`delete_inventory_vm.yml`](delete_inventory_vm.yml) | Delete EC2 instances matched from dynamic inventory |
| [`snapshot_ec2.yml`](snapshot_ec2.yml) | Snapshot EC2 volumes |
| [`restore_ec2.yml`](restore_ec2.yml) | Restore EC2 volumes from snapshot |
| [`resize_ec2.yml`](resize_ec2.yml) | Change EC2 instance type |
| [`display-ec2-stats.yml`](display-ec2-stats.yml) | Display workflow stats from prior jobs |
| [`cloud_report.yml`](cloud_report.yml) | Publish VPC HTML report to S3 |
| [`create_reports.yml`](create_reports.yml) | Publish EC2 tags HTML report to S3 |
| [`create_peer_network.yml`](create_peer_network.yml) | Create direct VPC peering lab infrastructure |
| [`delete_peer_network.yml`](delete_peer_network.yml) | Delete direct VPC peering lab infrastructure |
| [`create_transit_network.yml`](create_transit_network.yml) | Create transit gateway lab infrastructure |
| [`delete_transit_network.yml`](delete_transit_network.yml) | Delete transit gateway lab infrastructure |

## Inventory

A dynamic inventory source (**AWS Inventory**) pulls EC2 hosts into **Ansible Product Demos Inventory**. Keyed groups are created from EC2 tags (`blueprint`, `owner`, `purpose`, `deployment`, etc.).

## Post Setup

1. Add AWS access key and secret to the **AWS** credential created by setup.
2. Add a workshop credential password for Windows WinRM access.
3. Remove workshop inventory variables if present on the inventory Details page.
4. For **Create Keypair**, supply an SSH public key (see prior README steps for obtaining one from a demo node).

## Suggested Usage

**Deploy Cloud Stack in AWS** — Full workflow: keypair, VPC, five VMs, inventory sync, and reports.

**Cloud / AWS / Patch EC2 Workflow** — Snapshot, patch Linux instances, restore on failure.

## Known Issues

- Azure/GCP collection stubs are placeholders; only AWS is implemented today.
- Rebuild the Product Demos execution environment after pulling changes (`community.aws` is required).
