# ▶️ Playbooks Lxhome

> Declarative **Ansible playbooks** that orchestrate lxhome infrastructure  
> using reusable Galaxy collections.

<p align="center">
  <img src="https://img.shields.io/badge/IaC-Ansible-red?style=flat-square&logo=ansible" />
  <img src="https://img.shields.io/badge/Playbooks-Orchestration-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Environment-Homelab%20%26%20Private%20Cloud-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" />
</p>

---

## 📖 Overview

**Playbooks Lxhome** is the orchestration layer of the **lxhome** infrastructure.

While **Galaxy-Collection-Lxhome** provides the **building blocks**,  
this repository defines **how, when, and where** those blocks are applied.

These playbooks:
- Tie multiple collections together
- Define execution order
- Represent real infrastructure states
- Are safe to re-run at any time

Built on **:contentReference[oaicite:0]{index=0}**, designed for **repeatability, clarity, and scale**.

---

## 🧠 Philosophy

> *Collections define capabilities.  
> Playbooks define intent.*

- Playbooks are **thin**
- Logic lives in roles & collections
- Environments are explicit
- Idempotency is mandatory
- One command should rebuild everything

No ad-hoc SSH. No snowflakes.

---

## 🗂 Repository Structure

```txt
playbooks-lxhome/
├── inventories/        # Environment-specific inventories
│   ├── prod/
│   ├── staging/
│   └── lab/
│
├── group_vars/         # Group-level variables
├── host_vars/          # Host-specific overrides
│
├── bootstrap/          # Initial system provisioning
├── system/             # Base OS configuration
├── services/           # Core infrastructure services
├── kubernetes/         # Cluster orchestration
├── security/           # Security & hardening runs
│
├── site.yml            # Full infrastructure rollout
└── README.md
