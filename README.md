# Lab 04 - Infrastructure as Code with Terraform on Microsoft Azure

## Metadata & Scope

| Field | Value |

| :--- | :--- |

| **Document ID** | `SOP-AZ-TF-004` |

| **Title** | Lab 04 — Infrastructure as Code (IaC) with Terraform on Microsoft Azure |

| **Author & Owner** | Mathew McDonald |

| **Target Environment** | Microsoft Azure Subscription (Sandbox / Training) — Region: `East US` |

| **Execution Runtime** | Azure Cloud Shell (**Bash** mode) — Zero Local Installation Required |

| **Risk / Impact Level** | **Low** — Isolated sandbox Resource Group (`rg-lab04-tf-<yourname>`); $0.00/mo control-plane networking resources |

| **Last Updated** | 2026-12-28 |

### Operational Scope

This Standard Operating Procedure (SOP) transitions infrastructure provisioning from imperative Azure Portal ClickOps to declarative Infrastructure as Code (IaC) using HashiCorp Terraform. By executing this runbook end-to-end, an engineer will:

1. Initialize a Terraform workspace in Azure Cloud Shell (Bash) pinned to the `hashicorp/azurerm` (`~> 3.0`) provider.
2. Declaratively deploy a foundational Azure network topology: a **Resource Group**, **Virtual Network (VNet)**, and **Subnet**.
3. Perform an idempotent, zero-disruption live environment change by adding a **Network Security Group (NSG)** without modifying existing resources.
4. Deterministically decommission all provisioned resources with a single command while keeping Terraform state synchronized with Azure Resource Manager (ARM).

---

![Image.png](https://resv2.craft.do/user/full/f88276a6-83f0-afd7-6632-51c557b6945d/doc/CC77B295-B325-4E85-8CE4-5C4E2E33B2AF/C496BDFE-EBA3-4036-9382-91A96E2578E8_2/7K2sCyx35qtclm83yByExm6bTyiWyb6NtxZ06P3SmoQz/Image.png)

### Target Network Topology & Data-Plane Scope (`East US`)

- **Isolation Container:** Resource Group `rg-lab04-tf-<yourname>` pinned to `East US`.
- **Virtual Network (`vnet-terraform`):** Private RFC 1918 address space `10.0.0.0/16` (65,536 total IPv4 addresses).
- **Subnet (`snet-backend`):** Segmented CIDR slice `10.0.1.0/24` nested inside `vnet-terraform` (251 usable host IPs after Azure's 5 reserved subnet addresses: `.0`, `.1`, `.2`, `.3`, and `.255`).
- **Network Security Group (`nsg-web` — Phase 5):** Deployed inside `rg-lab04-tf-<yourname>` with Azure default security rules only.

> **Data-Plane Note:** In Phase 5, `nsg-web` is intentionally deployed as a standalone, **unassociated** resource to prove Terraform's incremental diff (`1 to add, 0 to change, 0 to destroy`). No traffic flowing through `snet-backend` is filtered by `nsg-web` until an `azurerm_subnet_network_security_group_association` resource binds them.

### Core Terraform Execution Model

| Concept / Command | Operational Role | Execution Cadence |

| :--- | :--- | :--- |

| **Declarative HCL (`main.tf`)** | Declares *what* the target state must look like, not imperative click steps; Terraform derives execution order automatically. | Author before `plan` / `apply` |

| **State File (`terraform.tfstate`)** | Terraform's authoritative record of Azure resource IDs, attributes, and dependency links. **Never delete, move, or hand-edit.** | Managed automatically by Terraform |

| `terraform init` | Downloads required provider plugins (`.terraform/`) and locks versions (`.terraform.lock.hcl`). | Once per project (or when providers change) |

| `terraform plan` | Computes a read-only diff between `main.tf`, `terraform.tfstate`, and live Azure ARM state. | **Before every `apply` — never skip** |

| `terraform apply` | Executes the approved plan to create or update Azure infrastructure and updates `terraform.tfstate`. | Only after reviewing `plan` output |

| `terraform destroy` | Destroys every resource tracked in `terraform.tfstate` in safe reverse-dependency order. | Lab/environment decommissioning |

---

## Architectural Decision Record (The "Why")

| ID | Decision | Rationale (Blast Radius, Cost & Operational Trade-Offs) |

| :--- | :--- | :--- |

| **ADR-01** | **Azure Cloud Shell (Bash)** over local workstation CLI or PowerShell | Eliminates local Terraform/Azure CLI installation drift, provides pre-authenticated ARM credentials, and persists `$HOME` across sessions via Azure Files. **Bash** is enforced because POSIX commands and quoting in this SOP fail or behave inconsistently under PowerShell. |

| **ADR-02** | **Declarative Terraform HCL** over Azure Portal ClickOps | Portal clicks are imperative, non-repeatable, and prone to human error. HCL produces an auditable, versionable single source of truth that recreates identical topologies across subscriptions and regions. |

| **ADR-03** | **Provider constraint `~> 3.0`** with mandatory `features {}` block | The pessimistic version operator `~> 3.0` permits non-breaking `3.x` minor/patch releases (`>= 3.0.0, < 4.0.0`) while blocking breaking `4.x` major upgrades (note: `azurerm 4.x` enforces an explicit `subscription_id` argument or `ARM_SUBSCRIPTION_ID`, whereas `3.x` inherits Cloud Shell's Azure CLI subscription automatically). The `features {}` block is required by the `azurerm` provider schema even when empty to activate default provider behaviors. |

| **ADR-04** | **Dedicated per-operator Resource Group (`rg-lab04-tf-<yourname>`)** | Enforces a strict blast-radius boundary for every operator sharing a subscription, prevents `Resource Group already exists` collisions, and simplifies inventory verification and teardown auditing. |

| **ADR-05** | **RFC 1918 CIDRs (`10.0.0.0/16` VNet, `10.0.1.0/24` Subnet)** | Allocates a scalable private address space supporting up to 256 `/24` subnets without re-IPing. Placing `snet-backend` at `10.0.1.0/24` reserves `10.0.0.0/24` for future gateway, firewall, or bastion tiers. |

| **ADR-06** | **Standalone `azurerm_subnet` resource** over inline VNet `subnet {}` block | Follows HashiCorp's official guidance: standalone subnet resources prevent state overwrites and attribute conflicts when attaching NSGs, route tables, or additional subnets independently. |

| **ADR-07** | **Implicit dependencies via attribute references** over explicit `depends_on` | Referencing `azurerm_resource_group.rg.name`, `azurerm_resource_group.rg.location`, and `azurerm_virtual_network.vnet.name` lets Terraform build an exact Directed Acyclic Graph (DAG) automatically while eliminating hardcoded duplicate strings and region-string drift. |

| **ADR-08** | **Unassociated, empty `nsg-web` in Phase 5** | Isolates the incremental-change experiment (`Plan: 1 to add, 0 to change, 0 to destroy`) with zero risk of disrupting or recreating existing subnet resources. |

| **ADR-09** | **Local `terraform.tfstate` in Cloud Shell** & $0.00 networking SKU cost | Resource Groups, VNets, Subnets, and NSGs carry **$0.00/month** Azure charges (only Cloud Shell's one-time persistent Azure Files share incurs pennies/month). Local state is intentionally scoped to a **single-operator ephemeral lab**; multi-engineer environments require remote state with locking (see [Production Readiness](#production-readiness--what-i-would-do-differently)). |

---

## Strict Prerequisites & RBAC

Confirm every requirement below before executing Phase 1.

### 1. Azure IAM / RBAC Roles

| Scope | Minimum Role | Required ARM Data/Control Actions |

| :--- | :--- | :--- |

| **Target Azure Subscription** | `Contributor` *(or `Owner`)* | `Microsoft.Resources/subscriptions/resourceGroups/read`, `write`, `delete`<br>`Microsoft.Network/virtualNetworks/read`, `write`, `delete`<br>`Microsoft.Network/virtualNetworks/subnets/read`, `write`, `delete`<br>`Microsoft.Network/networkSecurityGroups/read`, `write`, `delete` |

| **Cloud Shell Storage (First-Time Setup Only)** | `Contributor` *(or `Storage Account Contributor`)* | `Microsoft.Storage/storageAccounts/write` and Azure Files share creation for first-time Cloud Shell initialization (~60 seconds). |

> **Why:** Creating a Resource Group (`azurerm_resource_group`) occurs at the **Subscription** scope, not inside an existing RG. A resource-group-scoped Contributor role will fail with `AuthorizationFailed` during `terraform apply`.

### 2. Runtime, Tooling & Curriculum Prerequisites

| Prerequisite | Requirement / Version | Verification Method |

| :--- | :--- | :--- |

| **Azure Account & Subscription** | Active Azure subscription with Azure Portal access (`https://portal.azure.com`) | Sign in to Azure Portal |

| **Curriculum Context** | Completed Week 4 Video Modules | Confirmed by operator |

| **Shell Environment** | Azure Cloud Shell set to **Bash** (do **not** use PowerShell) | Top-left Cloud Shell dropdown shows `Bash` |

| **Terraform CLI** | Pre-installed in Cloud Shell (`>= 1.3.0` recommended for `azurerm ~> 3.0`) | `terraform version` |

| **Azure CLI (`az`)** | Pre-installed in Cloud Shell (`>= 2.50.0`) | `az version` & `az account show` |

| **Terraform Provider** | `hashicorp/azurerm` constrained to `~> 3.0` | Downloaded automatically via `terraform init` |

### 3. Network & Firewall Access Requirements

- **Operator Workstation → Azure Portal / Cloud Shell:** Outbound HTTPS (`TCP/443`) and WebSockets (`WSS/443`) to `portal.azure.com`, `shell.azure.com`, and `login.microsoftonline.com`.
- **Azure Cloud Shell Container → Public Endpoints:** Outbound HTTPS (`TCP/443`) to `registry.terraform.io` / `releases.hashicorp.com` (provider download) and `management.azure.com` (ARM API). *(Managed natively by Microsoft inside standard Cloud Shell unless deployed into a custom VNet-injected Cloud Shell.)*

### 4. Lab Naming Conventions

Replace `<yourname>` with your **lowercase first name**, using alphanumeric characters only — **no spaces, uppercase letters, or special characters** (e.g., `rg-lab04-tf-mathew` or `rg-lab04-tf-marcus`).

| Azure Resource | Terraform Resource Address | Exact Name to Use | Configuration / Scope |

| :--- | :--- | :--- | :--- |

| **Resource Group** | `azurerm_resource_group.rg` | `rg-lab04-tf-<yourname>` | Location: `East US` |

| **Virtual Network** | `azurerm_virtual_network.vnet` | `vnet-terraform` | Address Space: `10.0.0.0/16` |

| **Subnet** | `azurerm_subnet.subnet` | `snet-backend` | Address Prefix: `10.0.1.0/24` |

| **Network Security Group (Phase 5)** | `azurerm_network_security_group.nsg` | `nsg-web` | Default rules only (unassociated) |

| **Region** | `azurerm_resource_group.rg.location` | `East US` | Propagated to all child resources |

---

## Deterministic Execution Runbook

Execute every phase and numbered step in strict sequence. Do not skip intermediate validation checks.

---

### Phase 1: Open & Configure Azure Cloud Shell *(Est. 3 minutes)*

#### Step 1 — Log in to the Azure Portal

1. Open a modern web browser and navigate to `https://portal.azure.com`.
2. Sign in with your authorized Azure account credentials.

#### Step 2 — Launch Azure Cloud Shell

1. Locate the Cloud Shell icon (`>_`) in the top-right Azure Portal toolbar (immediately to the right of the global search bar) and click it.
2. **First-time Cloud Shell initialization only:** If prompted with a storage setup panel:
- Select your target **Azure Subscription**.
- Leave all remaining storage settings at their defaults.
- Click **Create**.
- Wait approximately **60 seconds** for Azure to provision the small persistent storage account that retains files across sessions.

> **Why:** Cloud Shell runs in an ephemeral Linux container; mounting a backing Azure Files share guarantees your `main.tf` and `terraform.tfstate` survive browser refreshes or container timeouts.

#### Step 3 — Select Bash (Not PowerShell) & Run Pre-Flight Check

1. Inspect the shell selector dropdown in the **top-left corner** of the Cloud Shell terminal pane.
2. Confirm it reads **Bash**. If it displays **PowerShell**, click the dropdown, select **Bash**, and confirm the switch.
3. Run the following pre-flight check to confirm your active Azure subscription and pre-installed Terraform binary:

```bash
terraform version && az account show --query "{subscriptionName:name, subscriptionId:id, state:state}" --output table
```

> **Why:** Verifying the active subscription prevents accidentally deploying resources into the wrong billing/production subscription when an operator has multi-subscription access. Confirm `State` is `Enabled` and `terraform` returns a valid version string before continuing.

#### Step 4 — Create and Enter the Project Directory

Run these exact commands in the Bash terminal:

```bash
mkdir terraform-lab


cd terraform-lab
```

**Checkpoint:** Confirm your shell prompt now ends with:

```other
~/terraform-lab$
```

> **Why:** Terraform evaluates **all** `.tf` files in the current working directory as a single root module. Isolating this lab in `~/terraform-lab` prevents accidental collisions with other Terraform configurations or state files in `$HOME`.

---

### Phase 2: Author the Terraform Configuration *(Est. 10 minutes)*

#### Step 5 — Open the Built-In Cloud Shell Code Editor

Run the following command to create and open `main.tf` in Cloud Shell's integrated editor:

```bash
code main.tf
```

A blank editor pane opens above the Bash terminal. **Do not close the terminal pane below it.**

#### Step 6 — Paste the Full Initial Terraform Configuration

Copy the entire block below — from the first `#` comment through the final closing `}` — and paste it into the **editor pane** (do **not** paste it into the terminal prompt):

```other
# — 1. Tell Terraform which provider to use ────────────────────────────────────


# The "provider" is the plugin that knows how to talk to Azure.


# version = "~> 3.0" means use version 3.x — anything from 3.0 upward (below 4.0).


terraform {


required_providers {


azurerm = {


source = "hashicorp/azurerm"


version = "~> 3.0"


}


}


}


  

# features {} is required by azurerm even when empty.


# It enables default behaviors that would otherwise need to be opted into.


provider "azurerm" {


features {}


}


  

# — 2. Resource Group ──────────────────────────────────────────────────────────


# Every Azure resource must live inside a resource group.


# CHANGE "<yourname>" to YOUR lowercase first name below.


resource "azurerm_resource_group" "rg" {


name = "rg-lab04-tf-<yourname>" # <-- CHANGE <yourname> TO YOUR LOWERCASE FIRST NAME


location = "East US"


}


  

# — 3. Virtual Network ─────────────────────────────────────────────────────────


# Notice: location and resource_group_name reference the resource group above.


# This creates an implicit dependency — Terraform will create the RG first automatically.


resource "azurerm_virtual_network" "vnet" {


name = "vnet-terraform"


location = azurerm_resource_group.rg.location


resource_group_name = azurerm_resource_group.rg.name


address_space = ["10.0.0.0/16"]


}


  

# — 4. Subnet ──────────────────────────────────────────────────────────────────


# 10.0.1.0/24 is a slice of the 10.0.0.0/16 VNet address space.


# A VNet can contain many subnets — each is a separate network segment.


resource "azurerm_subnet" "subnet" {


name = "snet-backend"


resource_group_name = azurerm_resource_group.rg.name


virtual_network_name = azurerm_virtual_network.vnet.name


address_prefixes = ["10.0.1.0/24"]


}
```

> **Why:** Every child resource references attributes from its parent (`azurerm_resource_group.rg.name`, `azurerm_resource_group.rg.location`, `azurerm_virtual_network.vnet.name`). This forces Terraform to resolve the creation order (`RG → VNet → Subnet`) automatically without fragile manual sequencing.

#### Step 7 — Personalize the Resource Group Name

1. Locate the `azurerm_resource_group` block in the editor:

```other
name = "rg-lab04-tf-<yourname>"
```

*(If copying from the original printed lab handout, this line reads `name = "rg-lab04-tf-jhante"`.)*

1. Replace `<yourname>` (or `jhante`) with your own **lowercase first name** — no spaces, no uppercase letters, no special characters (for example: `name = "rg-lab04-tf-mathew"`).

> **Why:** Resource Group names must be unique within an Azure subscription. Leaving a shared placeholder causes `terraform apply` to fail with a `Resource Group already exists` conflict if another operator already deployed that name.

#### Step 8 — Save and Close the Editor

You must save **before** closing — closing without saving discards your configuration.

| Action | Keyboard Shortcut | Alternative UI Action |

| :--- | :--- | :--- |

| **Save the file** | `Ctrl + S` | Click `...` (top-right of editor) → **Save** |

| **Close the editor** | `Ctrl + Q` | Click `...` (top-right of editor) → **Close Editor** *(or click the `X` icon)* |

After pressing `Ctrl + Q`, the editor panel closes and focus returns to your Bash prompt. If the editor remains visible (some browsers intercept `Ctrl + Q`), press `Ctrl + Q` again or click the `X` button in the top-right corner of the editor panel.

#### Step 9 — Confirm File Persistence

Print `main.tf` to stdout to verify it is saved, non-empty, and contains your exact personalized Resource Group name:

```bash
cat main.tf
```

> **Checkpoint:** Verify the full HCL configuration prints cleanly and `name = "rg-lab04-tf-<yourname>"` reflects your lowercase first name. If the terminal prints nothing or returns `No such file or directory`, repeat **Steps 5–8**.

---

### Phase 3: Deploy — The Core Terraform Workflow *(Est. 10 minutes)*

Always execute these three commands in exact order: `init` → `plan` → `apply`.

#### Step 10 — Initialize the Working Directory (`terraform init`)

Download the `hashicorp/azurerm` provider plugin and generate the dependency lock file:

```bash
terraform init
```

> **Why:** Terraform separates its core engine from cloud-specific API logic. `terraform init` downloads the exact `azurerm` `3.x` provider binary into `.terraform/` and writes `.terraform.lock.hcl` to guarantee deterministic provider versions across runs.

**Expected Terminal Output (final line):**

```other
Terraform has been successfully initialized!
```

> **Operational Note:** If `terraform init` fails with a transient network timeout inside Cloud Shell, wait **30 seconds** and re-run `terraform init`. If it fails three consecutive times, close Cloud Shell and reopen it from the portal toolbar to receive a fresh container instance.

#### Step 11 — Preview the Execution Plan (`terraform plan`)

Run a read-only dry run to inspect every planned creation before modifying Azure:

```bash
terraform plan
```

> **Why:** Never skip `terraform plan`. While this lab creates only three resources, in production environments with hundreds of live resources, `plan` is the primary safety gate preventing unintended in-place replacements or destructive outages.

**Expected Terminal Output (summary line):**

```other
Plan: 3 to add, 0 to change, 0 to destroy.
```

Verify the 3 resources queued for creation (`+`) are:

1. `azurerm_resource_group.rg`
2. `azurerm_virtual_network.vnet`
3. `azurerm_subnet.subnet`

*(If the count is not `3 to add`, inspect `main.tf` for accidentally omitted or malformed resource blocks before proceeding.)*

#### Step 12 — Apply the Configuration (`terraform apply`)

Execute the plan to build the Azure infrastructure:

```bash
terraform apply
```

1. Review the displayed execution plan one final time.
2. At the confirmation prompt (`Enter a value:`), type the complete word **`yes`** and press **Enter**.

> **Why:** Terraform intentionally rejects shorthand `y` and requires the full word `yes` as a deliberate human-in-the-loop safeguard against accidental production mutations.

Watch the live output progress in dependency order:

- `azurerm_resource_group.rg: Creating...` → `Creation complete`
- `azurerm_virtual_network.vnet: Creating...` → `Creation complete`
- `azurerm_subnet.subnet: Creating...` → `Creation complete`

**Expected Terminal Output (final line):**

```other
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

> **Critical Warning:** Terraform has now written `terraform.tfstate` inside `~/terraform-lab/`. This file is Terraform's sole record of your deployed Azure resource IDs. **Do not delete, move, rename, or manually edit `terraform.tfstate`.**

---

### Phase 4: Verify Initial Deployment in the Azure Portal *(Est. 5 minutes)*

Execute these manual Azure Portal checks to visually confirm that Terraform created real ARM resources matching your HCL code.

#### Step 13 — Locate Your Resource Group

1. Minimize Azure Cloud Shell by clicking the **minimize** (`—`) icon in the Cloud Shell toolbar.
2. In the Azure Portal top global search bar, type **Resource groups** and select **Resource groups** under Services.
3. Locate `rg-lab04-tf-<yourname>` in the list and click it to open its Overview blade.
4. Confirm your deployed virtual network (`vnet-terraform`) appears inside the Resource Group.

> **Portal UI Nuance:** In Azure Resource Manager, a Subnet (`Microsoft.Network/virtualNetworks/subnets`) is a nested child resource of its Virtual Network rather than a standalone top-level Resource Group row. Therefore, the Resource Group Overview table displays **1 top-level resource** (`vnet-terraform`), while `snet-backend` is verified inside the VNet blade in Step 14 (and Terraform state tracks all **3** resources: RG, VNet, and Subnet).

#### Step 14 — Verify Virtual Network and Subnet Configuration

1. Inside `rg-lab04-tf-<yourname>`, click **`vnet-terraform`** to open the Virtual Network blade.
2. Confirm the **Address space** displays `10.0.0.0/16` and the **Location** displays `East US`.
3. In the left navigation menu (under **Settings**), click **Subnets**.
4. Confirm **`snet-backend`** appears in the subnet list with address range **`10.0.1.0/24`**.

---

### Phase 5: Declarative Incremental Change — Add an NSG to a Live Environment *(Est. 8 minutes)*

This phase demonstrates idempotent delta execution: Terraform will add a new Network Security Group to the running environment without modifying or rebuilding the existing Resource Group, VNet, or Subnet.

#### Step 15 — Restore Cloud Shell and Reopen `main.tf`

1. Click the **Cloud Shell restore** icon (`>_` or restore bar) in the Azure Portal toolbar to bring your Bash session back into view.
2. Verify you are still in `~/terraform-lab` (if a session reset dropped you to `~`, run `cd ~/terraform-lab`).
3. Reopen `main.tf` in the integrated editor:

```bash
code main.tf
```

#### Step 16 — Append the Network Security Group Resource Block

1. Scroll to the **very bottom** of `main.tf`, placing your cursor on a new line **past the final closing `}`** of the `azurerm_subnet` block.
2. Append the exact block below — **do not modify any of the existing code above it**:

```other
# — 5. Network Security Group ──────────────────────────────────────────────────


# An NSG is a set of firewall rules that controls inbound and outbound traffic.


# This creates an empty NSG — explicit security rules would be added in production.


resource "azurerm_network_security_group" "nsg" {


name = "nsg-web"


location = azurerm_resource_group.rg.location


resource_group_name = azurerm_resource_group.rg.name


}
```

1. Save the file (`Ctrl + S`) and close the editor (`Ctrl + Q`, or click the `X` icon).

> **Why:** Referencing `azurerm_resource_group.rg.location` and `azurerm_resource_group.rg.name` binds the NSG into the same region and lifecycle container without duplicating hardcoded strings.

#### Step 17 — Plan the Incremental Change (`terraform plan`)

Run `terraform plan` to confirm Terraform isolates only the new resource:

```bash
terraform plan
```

**Expected Terminal Output (summary line):**

```other
Plan: 1 to add, 0 to change, 0 to destroy.
```

> **Why:** Terraform compares your updated `main.tf` against `terraform.tfstate` and live Azure ARM state, confirms that `rg`, `vnet`, and `subnet` already match desired state, and schedules **only** `azurerm_network_security_group.nsg` for creation. Zero existing resources are touched.

#### Step 18 — Apply the Incremental Change (`terraform apply`)

1. Deploy the new NSG into the live environment:

```bash
terraform apply
```

1. When prompted, type **`yes`** and press **Enter**.

**Expected Terminal Output (final line):**

```other
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

1. **Manual Portal Confirmation:** Switch back to the Azure Portal, open `rg-lab04-tf-<yourname>`, and click **Refresh**. Confirm **`nsg-web`** now appears alongside **`vnet-terraform`** (with **`snet-backend`** remaining intact inside `vnet-terraform` → **Subnets**).

---

## Verification & Smoke Testing

Run the deterministic validation commands below from `~/terraform-lab` **before** Phase 6 teardown to prove complete compliance with acceptance criteria. Replace `<yourname>` with your personalized lowercase name.

### Acceptance Criteria Checklist

| # | Criterion | Expected State | Status |

| :---: | :--- | :--- | :---: |

| 1 | Configuration syntax & schema validity | `terraform validate` exits `0` with no errors | ☐ |

| 2 | State tracking parity | `terraform state list` shows exactly **4** managed resources | ☐ |

| 3 | Zero configuration drift | `terraform plan -detailed-exitcode` exits `0` (`No changes`) | ☐ |

| 4 | Resource Group provisioned in `East US` | `rg-lab04-tf-<yourname>` has `provisioningState: Succeeded` | ☐ |

| 5 | VNet & Subnet CIDR match specification | `vnet-terraform` (`10.0.0.0/16`) contains `snet-backend` (`10.0.1.0/24`) | ☐ |

| 6 | Incremental NSG live in same RG & region | `nsg-web` exists in `rg-lab04-tf-<yourname>` (`eastus`, `Succeeded`) | ☐ |

### Automated CLI Smoke Tests

#### 1. Validate HCL Syntax, State Inventory, and Zero Drift

```bash
terraform validate


terraform state list


terraform plan -detailed-exitcode
```

**Expected Output:**

```other
Success! The configuration is valid.


  

azurerm_network_security_group.nsg


azurerm_resource_group.rg


azurerm_subnet.subnet


azurerm_virtual_network.vnet


  

No changes. Your infrastructure matches the configuration.
```

> **Why:** `terraform plan -detailed-exitcode` returns exit code `0` solely when desired state, state file, and live Azure ARM resources are 100% identical (exit code `2` indicates unexpected drift; exit code `1` indicates an error).

#### 2. Query Live Azure ARM State via Azure CLI

```bash
az group show \


--name rg-lab04-tf-<yourname> \


--query "{name:name, location:location, state:properties.provisioningState}" \


--output table


  

az network vnet show \


--resource-group rg-lab04-tf-<yourname> \


--name vnet-terraform \


--query "{vnet:name, addressSpace:addressSpace.addressPrefixes[0], subnets:subnets[].{name:name, prefix:addressPrefix}}" \


--output json


  

az network nsg show \


--resource-group rg-lab04-tf-<yourname> \


--name nsg-web \


--query "{name:name, location:location, state:properties.provisioningState}" \


--output table
```

**Expected Output:**

```other
Name Location State


----------------------- ---------- ---------


rg-lab04-tf-<yourname> eastus Succeeded
```

```json
{


"addressSpace": "10.0.0.0/16",


"subnets": [


{


"name": "snet-backend",


"prefix": "10.0.1.0/24"


}


],


"vnet": "vnet-terraform"


}
```

```other
Name Location State


------- ---------- ---------


nsg-web eastus Succeeded
```

---

## Rollback & Decommissioning

### Option A — Targeted Rollback (Revert Phase 5 NSG Only)

If you need to roll back **only** the Phase 5 NSG while keeping the Resource Group, VNet, and Subnet operational:

1. Open `main.tf` (`code main.tf`), remove the `resource "azurerm_network_security_group" "nsg" { ... }` block, save (`Ctrl + S`), and close (`Ctrl + Q`).
2. Preview the targeted removal:

```bash
terraform plan
```

Confirm output displays: `Plan: 0 to add, 0 to change, 1 to destroy.`

1. Execute the targeted rollback:

```bash
terraform apply
```

Type **`yes`** and press **Enter**.

---

### Option B — Full Decommissioning: Phase 6 — Destroy Everything *(Est. 5 minutes)*

Execute this single-command teardown when the lab is complete to eliminate residual cloud footprint and keep state synchronized.

#### Step 19 — Execute Full Environment Destruction (`terraform destroy`)

From `~/terraform-lab`, run:

```bash
terraform destroy
```

1. Inspect the destruction plan carefully and verify the summary line displays:

```other
Plan: 0 to add, 0 to change, 4 to destroy.
```

*(The four resources are `azurerm_subnet.subnet`, `azurerm_network_security_group.nsg`, `azurerm_virtual_network.vnet`, and `azurerm_resource_group.rg`.)*

1. When prompted (`Enter a value:`), type the complete word **`yes`** and press **Enter**.

**Expected Terminal Output (final line):**

```other
Destroy complete! Resources: 4 destroyed.
```

> **Critical Rule — Always Use `terraform destroy` Instead of Portal Deletion:** Manually deleting `rg-lab04-tf-<yourname>` through the Azure Portal leaves stale resource records inside `terraform.tfstate`, causing out-of-band state drift and potential errors on subsequent runs. `terraform destroy` guarantees ARM resources and state remain cleanly synchronized.

#### Step 20 — Verify Complete Resource Removal

Confirm teardown across **both** the Azure Portal and CLI:

1. **Manual Azure Portal Verification:**
- Navigate to **Resource groups** in the Azure Portal.
- Confirm `rg-lab04-tf-<yourname>` no longer appears in the list.
- *(Azure deletes Resource Groups asynchronously; if it still appears briefly, wait **30 seconds** and click **Refresh**.)*
1. **Deterministic CLI Verification:**

```bash
az group exists --name rg-lab04-tf-<yourname>


terraform state list
```

**Expected Output:**

- `az group exists` returns: `false`
- `terraform state list` returns: *(empty output — 0 tracked resources)*
1. **Optional Local Workspace Cleanup (Run ONLY After Step 20 Confirms 0 Resources):**

```bash
cd ~


rm -rf ~/terraform-lab
```

> **Cloud Shell Storage Cost Advisory:** Deleting `rg-lab04-tf-<yourname>` removes all lab networking resources ($0.00/mo). Your Cloud Shell backing storage account (typically in `cloud-shell-storage-<region>`) persists intentionally across future labs and costs only pennies per month; do **not** delete it unless you are permanently decommissioning Azure Cloud Shell for your account.

---

## Troubleshooting Matrix

| Symptom | Root Cause | Resolution |

| :--- | :--- | :--- |

| Error: `"Resource Group already exists"` during `terraform apply` | A Resource Group named `rg-lab04-tf-<yourname>` already exists in the subscription (from a prior lab attempt, another student, or manual Portal creation). | **Option 1 (Preferred):** Update `name` in `main.tf` to a unique lowercase name (e.g., `rg-lab04-tf-<yourname>02`), save, and re-run `terraform plan && terraform apply`.<br>**Option 2:** If you own the stale lab RG, delete it in the Azure Portal, wait for completion, and re-run `terraform apply`. |

| `terraform: command not found` | Cloud Shell initialized into a degraded container or incomplete session where the Terraform binary is not on `$PATH`. | Close Cloud Shell completely and reopen it from the top-right `>_` toolbar icon. Terraform is pre-installed in every healthy Cloud Shell session. |

| `Error: Invalid block definition` / `Syntax error on line X` | Missing closing brace `}`, unmatched quote `"`, or stray pasted character introduced while editing `main.tf`. | Run `code main.tf`, jump to line `X`, and verify every `{` has a matching `}` and every string has paired `"..."` quotes. Run `terraform fmt` and `terraform validate` to confirm clean syntax. |

| `terraform plan` shows `0 to add` (`No changes`) | Terraform already provisioned these resources and `terraform.tfstate` accurately tracks them as up to date. | This indicates healthy idempotency. If you intentionally want a clean rebuild from scratch, run `terraform destroy` first, then `terraform apply`. |

| `terraform apply` fails partway through | Transient Azure Resource Manager (ARM) API timeout, throttling, or subscription quota limit. | Wait 30 seconds and re-run `terraform apply`. Because Terraform tracks successfully created resources in `terraform.tfstate`, it skips completed resources and retries only the failed ones. |

| Cloud Shell editor does not close with `Ctrl + Q` | Host operating system or web browser intercepts `Ctrl + Q` (e.g., quit browser shortcut on Linux/macOS or custom keybindings). | Click the **`X`** close icon (or `...` → **Close Editor**) in the top-right corner of the Cloud Shell editor panel after saving with `Ctrl + S` (or `...` → **Save**). |

| `terraform init` hangs or fails with TLS/connection error | Transient outbound networking hiccup from the Cloud Shell container to `registry.terraform.io`. | Wait **30 seconds** and re-run `terraform init`. If it fails 3 consecutive times, close and relaunch Cloud Shell from the portal toolbar. |

| Bash syntax fails (`mkdir`, `cat`, or heredoc errors) | Cloud Shell is running in **PowerShell** mode instead of **Bash**. | Click the top-left terminal dropdown, switch from **PowerShell** to **Bash**, re-navigate with `cd ~/terraform-lab`, and retry. |

| `AuthorizationFailed` (`Microsoft.Resources/subscriptions/resourceGroups/write`) | Signed-in identity lacks Subscription-level `Contributor` (or `Owner`) RBAC permissions, or Cloud Shell is targeting the wrong subscription. | Run `az account list -o table` to verify subscriptions. Switch via `az account set --subscription "<SUBSCRIPTION_ID>"`, or request Subscription `Contributor` RBAC from your Azure administrator. |

| `Error: subscription_id is a required property` | Provider constraint was manually altered from `~> 3.0` to `>= 4.0` (AzureRM v4 breaking change). | Keep `version = "~> 3.0"` in `required_providers` for this lab, delete `.terraform.lock.hcl` and `.terraform/`, and re-run `terraform init`. (In v4+, explicitly set `subscription_id` or export `ARM_SUBSCRIPTION_ID`.) |

| Resource deleted manually in Azure Portal causes unexpected diff or destroy failure | Out-of-band ClickOps deletion caused `terraform.tfstate` to diverge from live Azure ARM state. | Run `terraform plan` to let Terraform refresh state from ARM and reconcile missing resources; run `terraform apply` to restore desired state or `terraform destroy` to clean up remaining tracked items. |

| `terraform.tfstate` accidentally deleted while resources still exist in Azure | Terraform lost resource-ID mappings and will attempt to create duplicate resources (failing with `already exists`). | **Lab recovery:** Delete `rg-lab04-tf-<yourname>` via `az group delete --name rg-lab04-tf-<yourname> --yes` to restore a clean slate.<br>**Enterprise recovery:** Never delete live resources—reconstruct state via `terraform import` (or restore a prior blob version from Remote State). |

---

## Key Lessons Learned (Lab Retrospective)

1. **Implicit Dependency Graphs Beat Manual Sequencing:** By referencing `azurerm_resource_group.rg.name`, `azurerm_resource_group.rg.location`, and `azurerm_virtual_network.vnet.name` directly inside downstream blocks, Terraform automatically builds a Directed Acyclic Graph (DAG). It creates `RG → VNet → Subnet` and `RG → NSG` cleanly—and reverses that exact graph during `terraform destroy`—without needing brittle `depends_on` meta-arguments.
2. **Idempotency & Minimal Blast Radius in Live Environments:** Phase 5 proves why Terraform is the industry standard: appending `azurerm_network_security_group.nsg` produced `Plan: 1 to add, 0 to change, 0 to destroy`. Terraform surgical diffing eliminates the risk of recreating or interrupting healthy live networking layers.
3. **Provider Pinning (`~> 3.0`) & `.terraform.lock.hcl` Prevent Surprise Breakage:** Pinning major version `3.x` prevents silent upgrades to `hashicorp/azurerm 4.x`, which introduced breaking requirements such as mandatory explicit `subscription_id` configuration. Committing `.terraform.lock.hcl` to version control ensures every teammate and CI runner uses bit-for-bit identical provider binaries.
4. **Azure ARM Hierarchy vs. Portal UI Expectations:** Subnets (`snet-backend`) are ARM child resources nested under `vnet-terraform`, not standalone top-level entries in the Resource Group overview table. Engineers must inspect `vnet-terraform → Subnets` (or query `az network vnet show` / `terraform state list`) to verify nested network topology accurately.
5. **Creating an NSG Does Not Automatically Protect Traffic:** Deploying `nsg-web` in Phase 5 provisions a valid ARM object containing Azure's default rules, but it enforces **zero** filtering on `snet-backend` until explicitly linked with `azurerm_subnet_network_security_group_association`. Always verify association resources during security reviews.
6. **Location String Consistency Prevents Spurious Diffs:** Azure accepts both display names (`"East US"`) and canonical short names (`"eastus"`), though ARM normalizes outputs to `"eastus"`. Inheriting `location = azurerm_resource_group.rg.location` across all child resources avoids case/whitespace mismatch drift.
7. **State File Sovereignty vs. ClickOps Drift:** `terraform.tfstate` is Terraform's memory. Mixing manual Azure Portal edits or deletions with Terraform-managed resources creates state drift and breaks deterministic operations—all lifecycle mutations (including teardown) must flow through Terraform.

---

## Production Readiness & What I Would Do Differently

This lab intentionally streamlines authentication, state storage, and modularity to focus on core IaC mechanics. Before promoting this architecture to a production Azure Landing Zone, every shortcut below must be hardened to enterprise standards.

### Lab Sandbox vs. Enterprise Production Gap Analysis

| Dimension | Lab 04 Implementation (Sandbox Shortcut) | Enterprise Production Standard |

| :--- | :--- | :--- |

| **State Storage & Locking** | Local `terraform.tfstate` inside single-user Cloud Shell home directory (no locking, no team sharing, no versioning). | **Remote `azurerm` Backend** in a dedicated Azure Storage Account with blob versioning, soft delete, private endpoint, Entra ID auth (`use_azuread_auth = true`), and native Azure Blob lease locking. |

| **Identity & Authentication** | Interactive user session inherited from Azure Cloud Shell (`Contributor` at Subscription scope). | **Zero Standing Privileges & Passwordless OIDC:** GitHub Actions / Azure DevOps Federated Identity Credentials authenticating to a least-privilege Managed Identity / App Registration scoped strictly to target Management Group or RG. |

| **Network Security (NSG)** | Empty, unassociated `nsg-web` relying solely on Azure defaults (which allow all intra-VNet and outbound internet traffic). | Explicit least-privilege inbound/outbound rules, mandatory **`azurerm_subnet_network_security_group_association`**, explicit deny-all-inbound/egress rules as required, and **Azure Policy** auditing/denying subnets created without an NSG. |

| **Code Modularity & Standards** | Single monolithic `main.tf` with hardcoded CIDR strings, region, and zero resource tags. | Multi-file structure (`versions.tf`, `providers.tf`, `variables.tf`, `locals.tf`, `main.tf`, `outputs.tf`, `*.tfvars`), versioned **Azure Verified Modules (AVM)**, and mandatory FinOps/governance tags (`environment`, `owner`, `cost_center`, `managed_by`). |

| **CI/CD & Change Governance** | Manual interactive CLI execution (`terraform apply` from browser terminal). | **GitOps Pull Request Workflow:** PR runs `terraform fmt -check`, `terraform validate`, `tflint`, `trivy`/`checkov` security scan, and `terraform plan -out=tfplan` (posted to PR). Merge to protected `main` requires peer approval and applies the exact saved `tfplan` artifact. |

| **Deletion Protection & Blast Radius** | Single `terraform destroy` wipes all networking instantly. | Apply `lifecycle { prevent_destroy = true }` and Azure **CanNotDelete** resource locks on core hub/spoke VNets; split state files by blast radius (separate state for Foundation Networking vs. Application Workloads). |

| **High Availability & Scale** | Single-region (`East US`), single VNet, single subnet (`snet-backend`). | Multi-region **Hub-and-Spoke** or **Azure Virtual WAN** topology, IPAM-allocated non-overlapping CIDRs, multi-tier subnet segmentation (`snet-web`, `snet-app`, `snet-data`, `AzureBastionSubnet`), **Azure Firewall** egress inspection, and **Azure DDoS Protection Standard**. |

| **Observability & Drift Detection** | Manual one-time Portal visual inspection. | **VNet Flow Logs** *(replacing legacy NSG Flow Logs)* + **Azure Network Watcher Traffic Analytics**, Azure Activity Logs routed to a central **Log Analytics Workspace**, automated nightly `terraform plan -detailed-exitcode` drift-detection alerts, and Azure Monitor alerts on unauthorized ARM changes. |

### Production Refactoring Blueprint

1. **Remote State Backend (`backend.tf`):**

```other
terraform {


required_version = ">= 1.9.0"


  

backend "azurerm" {


resource_group_name = "rg-tfstate-prod-eastus"


storage_account_name = "sttfstateprod001"


container_name = "tfstate"


key = "networking/lab04-prod.tfstate"


use_azuread_auth = true


}


}
```

1. **Enforce NSG Binding & Least-Privilege Rules:**
- Add explicit `security_rule` resources (`azurerm_network_security_rule`) for required ports only and bind `nsg-web` to the target subnet via `azurerm_subnet_network_security_group_association`.
- Enforce a dedicated `snet-web` vs. `snet-backend` separation so web-tier rules (`nsg-web`) are never mismatched onto a backend subnet (`snet-backend`).
1. **Automate with GitHub Actions CI/CD:**
- **On Pull Request:** `terraform fmt -check -recursive` → `terraform init` → `terraform validate` → `trivy config .` → `terraform plan -out=tfplan` → publish plan diff to PR comment.
- **On Merge to `main` (Environment Approval Gate):** Restore exact `tfplan` artifact → `terraform apply -auto-approve tfplan` (eliminating time-of-check/time-of-use drift between review and apply).
- **Scheduled Cron (Daily):** Run `terraform plan -detailed-exitcode`; trigger Slack/Teams/PagerDuty alert on exit code `2` (out-of-band drift detected).

---

## Operator Knowledge Check

Verify mastery of every operational concept from Lab 04 before closing out:

1. **What does `terraform init` download, and why is it mandatory before running `plan` or `apply`?**

View Reference Answer

<code>terraform init</code> reads the <code>required_providers</code> block in <code>main.tf</code>, downloads the <code>hashicorp/azurerm</code> (<code>~> 3.0</code>) provider plugin binary into <code>.terraform/</code>, and generates <code>.terraform.lock.hcl</code>. Without the provider plugin, Terraform's core engine has no translation layer to authenticate with or issue API calls to Azure Resource Manager.

1. **What is the operational difference between `terraform plan` and `terraform apply`?**

View Reference Answer

<code>terraform plan</code> is strictly <strong>read-only</strong>: it compares <code>main.tf</code>, <code>terraform.tfstate</code>, and live Azure state to preview proposed additions, changes, and destructions without touching Azure. <code>terraform apply</code> executes that plan against the ARM API to actually create, update, or destroy resources and updates <code>terraform.tfstate</code>.

1. **What is `terraform.tfstate`, and why must you never manually delete it?**

View Reference Answer

<code>terraform.tfstate</code> is Terraform's mapping database recording every managed Azure resource ID, configuration attribute, and dependency relationship. Deleting it causes Terraform to lose track of live resources—future runs will attempt to recreate already-existing resources (failing with conflicts) and <code>terraform destroy</code> will no longer know what to clean up.

1. **Why did `terraform plan` in Phase 5 report `1 to add, 0 to change, 0 to destroy` instead of `4 to add`?**

View Reference Answer

Because Terraform is declarative and stateful. It compared the updated <code>main.tf</code> against <code>terraform.tfstate</code> and live Azure state, verified that the Resource Group, VNet, and Subnet already existed with zero attribute drift, and isolated only the newly appended <code>azurerm_network_security_group.nsg</code> resource.

1. **Why must you always use `terraform destroy` instead of deleting the Resource Group manually in the Azure Portal?**

View Reference Answer

Deleting resources manually in the Portal removes them from Azure while leaving stale entries in <code>terraform.tfstate</code>, creating out-of-band drift and breaking Terraform's state synchronization. Running <code>terraform destroy</code> tears down resources cleanly in reverse dependency order and removes them from <code>terraform.tfstate</code> simultaneously.

