# cluster-k8s-with-terraform-on-proxmox
Costruzione di un cluster k8s con kubeadm su VM proxmox utilizzando Terraform per configurazione infrastruttura

## Prerequisiti

- Terraform installato (>= 1.0)
- Accesso a un cluster Proxmox con credenziali API
- kubectl installato per la gestione del cluster
- SSH key pair per l'accesso alle VMs

## Architettura

Il cluster sarà composto da:
- 1 o più nodi Control Plane (master)
- N nodi Worker
- Tutte le VMs create su Proxmox

## Schema delle Operazioni

### 1. Preparazione Infrastruttura Proxmox

- Configurare API token in Proxmox
- Preparare template VM base (Ubuntu/Debian) con:
  - Cloud-init configurato
  - Pacchetti base installati (curl, apt-transport-https, etc.)
  - SSH abilitato

### 2. Configurazione Terraform

- Definire provider Proxmox
- Configurare variabili:
  - Credenziali Proxmox API
  - Specifiche VMs (CPU, RAM, storage)
  - Network configuration
  - SSH keys

### 3. Provisioning VMs con Terraform

```bash
terraform init
terraform plan
terraform apply
```

Operazioni eseguite:
- Creazione VMs per control plane
- Creazione VMs per worker nodes
- Configurazione networking
- Assegnazione indirizzi IP statici
- Setup cloud-init per configurazione iniziale

### 4. Preparazione Nodi per Kubernetes

Su tutte le VMs (via cloud-init o Ansible):
- Disabilitare swap
- Configurare moduli kernel necessari
- Installare container runtime (containerd/CRI-O)
- Installare kubeadm, kubelet, kubectl
- Configurare firewall/iptables

### 5. Inizializzazione Cluster con kubeadm

**Sul nodo Control Plane:**
```bash
kubeadm init --pod-network-cidr=10.244.0.0/16
```

- Salvare il comando `kubeadm join` generato
- Configurare kubeconfig per kubectl

### 6. Installazione Network Plugin

```bash
kubectl apply -f [calico/flannel/weave/cilium]
```

### 7. Join dei Worker Nodes

Su ogni worker node:
```bash
kubeadm join <control-plane-ip>:6443 --token <token> --discovery-token-ca-cert-hash <hash>
```

### 8. Verifica Cluster

```bash
kubectl get nodes
kubectl get pods -A
kubectl cluster-info
```

## Struttura del Progetto

```
.
├── main.tf              # Configurazione principale Terraform
├── variables.tf         # Variabili di input
├── outputs.tf           # Output (IPs, informazioni VMs)
├── providers.tf         # Configurazione provider Proxmox
├── terraform.tfvars     # Valori variabili (non committare!)
├── modules/
│   ├── vm/              # Modulo per creazione VMs
│   └── network/         # Modulo per configurazione rete
└── scripts/
    ├── setup-node.sh    # Script preparazione nodi
    └── init-cluster.sh  # Script inizializzazione cluster
```

## Utilizzo

1. Clonare la repository
2. Copiare `terraform.tfvars.example` in `terraform.tfvars` e configurare
3. Eseguire `terraform init`
4. Eseguire `terraform apply`
5. Seguire gli script per configurare Kubernetes

## Automazione Completa (Opzionale)

Integrare con Ansible o script Terraform provisioner per:
- Installazione automatica container runtime
- Installazione automatica kubeadm/kubelet/kubectl
- Inizializzazione automatica cluster
- Join automatico dei worker nodes

## Note Importanti

- Assicurarsi che le VMs abbiano connettività di rete
- Configurare DNS correttamente
- Mantenere sincronizzati gli orologi (NTP)
- Fare backup della configurazione etcd
- Proteggere i token di join e i certificati

## Risorse

- [Documentazione Kubernetes](https://kubernetes.io/docs/)
- [Kubeadm Setup](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [Terraform Proxmox Provider](https://registry.terraform.io/providers/Telmate/proxmox/latest)

## Licenza

Apache 2.0
