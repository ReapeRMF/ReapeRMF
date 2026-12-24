# Air-Gapped OpenShift Bare-Metal Pipeline

Modular, standalone, idempotent automation that builds an offline bastion, discovers bare-metal hardware over PXE, lets you configure the cluster in a web UI, and installs OpenShift — with or without working iLO/iDRAC BMCs.

## How it fits together

```mermaid
flowchart LR
  A[Bastion Media] --> B[PXE Hardware Discovery] --> C["Web UI (:3003)"] --> D[OpenShift Cluster]
```

```text
Bastion Media -> PXE Hardware Discovery -> Web UI (:3003) -> OpenShift Cluster
```

**Both boot paths work.** If your servers have working iLO/iDRAC management controllers, the pipeline can boot them for you automatically over Redfish virtual media. If the iLO/iDRAC is missing or broken, leave the BMC fields blank and boot each server yourself over PXE/iPXE or from a USB ISO.

## The repositories

| Repository | Its job |
| --- | --- |
| [btb-public](https://github.com/ReapeRMF/btb-public) | Offline bastion ISO builder and OpenShift installer roles (public, sanitized bastion/builder Ansible automation). |
| [ocp-airgap](https://github.com/ReapeRMF/ocp-airgap) | PXE/iPXE hardware discovery Ansible collection (`reapermf.ocp_discovery`), plus the [Field Handbook](https://github.com/ReapeRMF/ocp-airgap/blob/main/docs/FIELD_HANDBOOK.md). |
| [ocp-metal-ui](https://github.com/ReapeRMF/ocp-metal-ui) | Web UI (`:3003`) to review discovered hosts, map NICs and disks, and generate install configs. |
| [ocp-bastion-bootc](https://github.com/ReapeRMF/ocp-bastion-bootc) | Immutable `bootc` bastion container and ISO builder (a modern alternative to kickstart). |
| [ocp-virtual-metal-lab](https://github.com/ReapeRMF/ocp-virtual-metal-lab) | Local KVM/libvirt + `sushy-tools` virtual bare-metal lab for testing on a laptop. |

## New to Git or Linux? Start here

Start with the [Field Handbook](https://github.com/ReapeRMF/ocp-airgap/blob/main/docs/FIELD_HANDBOOK.md). It walks through the whole pipeline in plain English, step by step.

Every repository above also has a plain-English **Start Here / Download ZIP** box near the top of its README, so you can download and use it without knowing Git.
