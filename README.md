# GCP Workstation Infrastructure

> [!IMPORTANT]
> Accurate as of 12/1/2026.
>
> **Disclaimer:** I work for Google, but this is a personal open-source repository licensed under [Apache-2.0](LICENSE). This is not an officially supported Google product, and it is provided as-is without warranty.

Terraform manifests and automation scripts to provision a secure, private development workstation on Google Cloud Platform.

---

## What This Repo Is

A repeatable Terraform configuration that provisions:
* A private GCP VPC network with Cloud NAT egress.
* A Compute Engine VM (`workstation-vm`) and managed Cloud Workstations.
* A secondary persistent SSD for user data and `/home`.
* A headless desktop environment (Xfce4 + Chrome Remote Desktop).
* A Nix-managed CLI developer toolchain.

---

## How It Works

* **Networking**: Private subnetwork with no external IPs. Inbound traffic uses Identity-Aware Proxy (IAP) tunnels. Outbound traffic routes through Cloud NAT.
* **Persistent Data**: User home (`/home/<user>`) bind-mounts from a dedicated persistent SSD (`/mnt/data`). Data and dotfiles survive OS reinstalls.
* **Tooling**: Base GUI and system packages install via startup scripts. User tools (`gcloud`, `opentofu`, `pack`, `jupyter`, `antigravity-cli`) install via a Nix profile flake and post-create bootstrap.
* **Cost Controls**: An automated schedule stops the VM nightly at 10:00 PM.

---

## Architecture

```mermaid
flowchart TB
    subgraph CLIENT["Developer Client"]
        VSCode["VS Code (Remote - SSH)"]
        Browser["Chrome Remote Desktop"]
    end

    subgraph GCP["Google Cloud Platform Project"]
        direction TB

        subgraph SECURITY["Access & Identity"]
            IAP["Identity-Aware Proxy (IAP)<br/><code>iap.googleapis.com</code>"]
            SA["IAM Service Account<br/><code>workstation-vm-sa</code>"]
            POLICY["Resource Policy<br/><code>nightly-shutdown (10:00 PM)</code>"]
        end

        subgraph VPC["VPC Network: <code>workstation-vpc</code>"]
            SUBNET["Subnet: <code>workstation-subnet</code><br/>(10.10.0.0/24 - Private IP Only)"]

            VM["Compute Engine VM: <code>workstation-vm</code><br/>• Machine: n2-standard-8 (No Public IP)<br/>• OS: Ubuntu 24.04 / NixOS<br/>• Desktop: Xfce4 + CRD Service<br/>• Tooling: Nix Toolchain + agy"]

            DISK[("Secondary Disk: <code>workstation-mirror-data</code><br/>• 200 GB SSD (/mnt/data)<br/>• Persistent /home bind-mount")]

            NAT["Cloud Router & Cloud NAT<br/><code>workstation-nat</code>"]
        end
    end

    INTERNET["Internet / Package Mirrors"]

    %% Traffic flows
    VSCode -->|"SSH via IAP (Port 22)"| IAP
    IAP -->|"Private TCP Forwarding"| VM
    Browser -->|"WebRTC Desktop Stream"| VM

    VM ---|"Attaches Secondary Storage"| DISK
    SA -.->|"IAM Roles & Logging"| VM
    POLICY -.->|"Nightly Stop Schedule"| VM

    VM -->|"Outbound Requests"| SUBNET
    SUBNET --> NAT
    NAT -->|"Outbound NAT Egress"| INTERNET
```

---

## Included Tooling & Packages

### AI & Developer Agents
* **Antigravity CLI (`agy`)**: Google Antigravity agent CLI configured for Vertex AI (`scripts/run-antigravity.sh`).

### Cloud & Infrastructure
* **Google Cloud SDK (`gcloud`)**: Official GCP management CLI.
* **OpenTofu (`tofu`)**: Open-source Infrastructure as Code engine.

### Containers & Build Tooling
* **Docker CE**: Container daemon and CLI (configured with `/mnt/data/docker` storage).
* **Cloud-Native Buildpacks (`pack`)**: Build OCI container images from source code without Dockerfiles.

### Languages & Runtimes
* **Node.js 22**: JavaScript runtime with `npm` and `npx`.
* **Python 3**: Complete environment bundled with `pip`, `ipykernel`, `jupyter`, and `notebook`.

### Remote Desktop & GUI
* **Xfce4**: Lightweight Linux desktop environment.
* **Chrome Remote Desktop**: Browser-based remote GUI streaming.
* **Google Chrome**: Web browser.

### Terminal & Productivity Utilities
* `ripgrep` (`rg`), `tmux`, `htop`, `tree`, `jq`, `rsync`, `curl`, `wget`, `unzip`, `file`, `git`.

---

## Configuration (`terraform.tfvars`)

Copy `infrastructure/terraform.tfvars.example` to `infrastructure/terraform.tfvars`:

```hcl
project_id              = "your-gcp-project-id"
region                  = "us-central1"
zone                    = "us-central1-a"
machine_type            = "n2-standard-8"
boot_disk_size_gb       = 50
persistent_disk_size_gb = 200
shutdown_timezone       = "America/New_York"
```

### Key Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `project_id` | **Required.** GCP project ID. | - |
| `region` | GCP region for resources. | `us-central1` |
| `zone` | GCP zone for the VM. | `us-central1-a` |
| `machine_type` | Compute Engine machine type. | `n2-standard-8` |
| `persistent_disk_size_gb` | Size of persistent data disk (GB). | `200` |
| `shutdown_timezone` | Timezone for nightly VM shutdown. | `America/New_York` |
| `os_flavor` | Boot image flavor: `ubuntu` or `nixos`. | `ubuntu` |

---

## Quickstart

### 1. Authenticate with Google Cloud
```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

### 2. Deploy Infrastructure
```bash
cd infrastructure
cp terraform.tfvars.example terraform.tfvars
# Update terraform.tfvars with your project ID
terraform init
terraform apply
```

### 3. Bootstrap Developer Tools
Connect to the instance via IAP:
```bash
gcloud compute ssh workstation-vm --zone=us-central1-a --tunnel-through-iap
```
Run the post-create bootstrap script inside the VM:
```bash
/mnt/data/repos/gcp-workstation/scripts/post-create.sh
```

---

## Remote Access via VS Code

Connect to the private VM from your local machine using the VS Code **Remote - SSH** extension.

### 1. Add SSH Configuration
Add this block to `~/.ssh/config` on your local system:

```sshconfig
Host gcp-workstation
    HostName workstation-vm
    User YOUR_USERNAME
    ProxyCommand gcloud compute start-iap-tunnel workstation-vm 22 --listen-on-stdin --zone=us-central1-a --project=YOUR_PROJECT_ID
    IdentityFile ~/.ssh/google_compute_engine
```

### 2. Connect in VS Code
1. Open VS Code locally.
2. Press `F1` (or `Cmd+Shift+P` / `Ctrl+Shift+P`).
3. Select **Remote-SSH: Connect to Host...**
4. Click **`gcp-workstation`**.
5. Open your workspace directory (`/mnt/data/repos`).
