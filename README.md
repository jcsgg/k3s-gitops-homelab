# ⚡ Cloud-Native GitOps Homelab

Welcome to my personal infrastructure repository! This project serves as an **Infrastructure as Code (IaC)** and **GitOps** showcase, demonstrating modern Site Reliability Engineering (SRE) and DevOps practices. 

This homelab is continuously evolving, focusing on high-availability, declarative state management, and lightweight container orchestration.

## 🏗️ Architecture Overview

The core of this infrastructure is built on a bare-metal Kubernetes cluster, utilizing modern networking and continuous delivery tools:

* **Kubernetes Engine:** [K3s](https://k3s.io/) - Chosen for its lightweight footprint and CNCF-certified compliance.
* **Networking & Ingress:** [Cilium](https://cilium.io/) - Leveraging eBPF for high-performance networking, Load Balancing, and Ingress control, replacing the standard kube-proxy.
* **GitOps Controller:** [ArgoCD](https://argoproj.github.io/cd/) - Ensuring the cluster state matches the Git repository automatically (Continuous Deployment/Reconciliation).
* **Storage:** Kubernetes Persistent Volume Claims (PVCs) managing localized storage for media and application state.

## 🚀 The GitOps Flow

1.  Infrastructure and application manifests are updated in this repository.
2.  **ArgoCD** detects the changes (via polling or webhooks).
3.  ArgoCD automatically applies the changes to the K3s cluster, ensuring a Single Source of Truth.
4.  Manual changes made directly to the cluster are automatically reverted (Self-Healing).

## 🎵 Current Application Stack

Currently, the cluster is orchestrating a high-fidelity, self-hosted audio streaming stack:

* **[Navidrome](https://www.navidrome.org/):** Modern, fast, and open-source Music Server compatible with Subsonic API. Delivering bit-perfect FLAC audio.
* **[Lidarr](https://lidarr.audio/):** Music collection manager for Usenet and BitTorrent users.

### 🚧 Roadmap & Future Deployments

* [ ] **Jellyfin:** Deploying a fully open-source media system for video streaming.
* [ ] **Cert-Manager & ExternalDNS:** Automating TLS certificates (Let's Encrypt) and DNS record management.
* [ ] **Observability Stack:** Prometheus, Grafana, and Loki for comprehensive cluster monitoring and log aggregation.
* [ ] **Secret Management:** Integrating External Secrets Operator (ESO) or Sealed Secrets.

## ⚙️ How to Bootstrap (Local Reproduction)

*Instructions for setting up this cluster from scratch.*

1. Install K3s with Cilium enabled.
2. Install ArgoCD via standard manifests.
3. Apply the root Application pointing to this repository:
   ```bash
   kubectl apply -f bootstrap/argocd-root-app.yaml