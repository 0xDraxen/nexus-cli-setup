# 🚀 Nexus Testnet III CLI Setup Guide
![Nexus](/1.png)

Run and contribute to **Nexus Testnet III** by operating a prover node via CLI.

---

## 📖 Overview

Nexus is a Layer 1 blockchain designed for verifiable, high-performance computation.

It unifies global node compute into a coordinated system where execution is validated through cryptographic proofs, with a long-term objective of producing a Universal Proof representing the chain’s computation.

This guide walks you through setting up a Nexus prover node using a VPS and CLI.

---

## 🖥 Requirements

- OS Ubuntu 24.04
- Minimum 4GB RAM (recommended)
- Node ID from Nexus dashboard

### VPS Provider Example
👉 https://contabo.com/en/

### Create Node ID
👉 https://app.nexus.xyz/nodes

---

## ⚙️ Installation Steps

### 1️⃣ Update System

```bash
sudo apt update && sudo apt upgrade -y
```

### 2️⃣ Install Required Packages
```bash
sudo apt install screen curl -y
```

### 3️⃣ Start Screen Session
```bash
screen -S nexus
```

### 4️⃣ Install Nexus CLI
```bash
curl https://cli.nexus.xyz/ | sh
```

### 5️⃣ Start the Prover
```bash
source ~/.bashrc
nexus-network start --node-id <your-node-id>
```
Replace `<your-node-id>` with your actual Node ID.

If successful, your prover will begin contributing compute and earning Testnet III points.

## 🖥 Screen Commands

Detach (keep running in background): 
`CTRL` + `A` + `D`

Return to session:
```bash
screen -r nexus
```

Kill session:
```bash
screen -XS nexus quit
```