# Hi, I'm Shaun Walker 👋

**Cloud Engineer · Microsoft Azure · Terraform · RHCSA**
📍 Austin, TX · [LinkedIn](https://linkedin.com/in/shaun-walker04)

I build and operate Azure infrastructure with code: networking, identity, security guardrails, patching and migrations. When something breaks, I trace it to the root cause, fix it and document it so it doesn't happen again.

---

## ⭐ Featured project

### [azure-hybrid-ops-lab](https://github.com/ShaunWalker-tech/azure-hybrid-ops-lab)
A hybrid on-prem + Azure operations lab, built entirely with **Terraform**.
- **Patch management:** Azure Update Manager scans and installs across Windows Server and RHEL (**46 patches, 0 failures**), plus a weekly maintenance window defined as code
- **Active Directory + Group Policy:** a new domain, OU structure, users and groups, a GPO linked to an OU, and a domain-joined client verified with `gpresult`
- **Troubleshooting log:** real quota, capacity and region issues I hit, with the root cause and fix for each

---

## 🛠️ What I work with

| Area | Tools |
|---|---|
| **Cloud** | Microsoft Azure (VMs, VNets, NSGs, Storage, Azure SQL), AWS |
| **Infrastructure as Code** | Terraform |
| **Identity & Security** | Entra ID RBAC, Azure Policy, Key Vault, Managed Identity, Defender for Cloud |
| **Operations** | Azure Update Manager, Azure Monitor, Log Analytics, Azure Migrate |
| **Scripting & CI/CD** | PowerShell, Azure CLI, Bash, Git, GitHub Actions |
| **Operating systems** | Windows Server, Red Hat Enterprise Linux (RHCSA) |

---

## 🚀 Highlights
- Migrated a Windows Server 2022 workload **from AWS to Azure** with Azure Migrate and Terraform, with a **3 minute 21 second cutover**
- Documented **23 migration errors** with their root causes, and wrote a **PowerShell pre-flight script** to catch the environmental ones before they happen
- Removed all hardcoded credentials using **Key Vault + Managed Identity**, and enforced cost and size guardrails with **Azure Policy** and budget alerts

---

## 📂 More labs
- **[Azure-Cloud-Labs](https://github.com/ShaunWalker-tech/Azure-Cloud-Labs):** step-by-step Azure labs with architecture diagrams and notes
- **[linux-homelab](https://github.com/ShaunWalker-tech/linux-homelab):** RHEL administration projects and RHCE prep

## 📚 Currently learning
AZ-900 (exam scheduled) · Kubernetes · VMware-to-Azure migration · Fortinet firewalls
