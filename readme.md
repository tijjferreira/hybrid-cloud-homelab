# Hybrid Cloud Home Lab: On-Premises & Cloud Architecture

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat&logo=terraform)
![Ansible](https://img.shields.io/badge/Ansible-Configuration-EE0000?style=flat&logo=ansible)
![Proxmox](https://img.shields.io/badge/Proxmox-Virtualization-E57000?style=flat&logo=proxmox)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=flat&logo=linux&logoColor=black)
![AWS Cloud Practitioner](https://img.shields.io/badge/AWS-Cloud_Practitioner-232F3E?style=flat&logo=amazon-aws)

Infraestrutura híbrida automatizada criada para validar na prática os pilares de arquitetura em nuvem (**AWS Cloud Practitioner**), **Infraestrutura como Código (IaC)**, **Gerenciamento de Configuração**, **Alta Disponibilidade (Multi-AZ)** e **Administração Linux**.

---

## Arquitetura e Topologia

O laboratório integra uma estação de controle local, dois servidores físicos bare-metal simulando Zonas de Disponibilidade distintas e uma instância pública na nuvem interligados via rede mesh criptografada:

```text
                       +---------------------------------------+
                       |       Acer Nitro 5 (Windows 11)       |
                       |   WSL2 Ubuntu 24.04 (Control Node)    |
                       |  Terraform | Ansible | Git | AWS CLI  |
                       +-------------------+-------------------+
                                           |
                       VPN Mesh Criptografada (Tailscale / SSH)
                                           |
            +------------------------------+------------------------------+
            |                              |                              |
            v                              v                              v
+-----------------------+      +-----------------------+      +-----------------------+
|   Dell Vostro 3486    |      |   HP EliteBook 2560p  |      |  Oracle Cloud (OCI)   |
|  Compute Node 01 (AZ1)|      |  Compute Node 02 (AZ2)|      | Cloud Edge / Bastion  |
|   Proxmox VE (16GB)   |      |   Proxmox VE (8GB)    |      | Ubuntu 24.04 (1GB+2G) |
| VMs App / DB / MinIO |      | Failover / Monitor   |      | Reverse Proxy / VPN   |
+-----------------------+      +-----------------------+      +-----------------------+

---

## 💻 Inventário de Hardware e Alocação de Papéis

| Dispositivo | CPU / RAM / Disk | OS Base | Função na Arquitetura | Conceito AWS Mapeado |
| :--- | :--- | :--- | :--- | :--- |
| **Acer Nitro 5** | Core i5 / 16GB-32GB / SSD | Windows 11 + WSL2 | Control Node (Ansible/Terraform) + Primary Compute | AWS Cloud9 / Management Host / AZ-1 |
| **Dell Vostro 3486** | Core i3 / 8GB-16GB / SSD+HDD | Ubuntu Server 24.04 LTS | Gateway Local, DNS Pi-hole, Storage NFS/iSCSI | AWS Storage Gateway / Route 53 Resolver |
| **HP EliteBook 2560p** | Core i5 / 8GB / SSD | Proxmox VE / Ubuntu | Worker Node Secundário + Target Backup | AWS Availability Zone 2 (AZ-2) |
| **Oracle Cloud (OCI)** | Ampere A1 / 4 vCPU / 24GB | Ubuntu 22.04 / 24.04 | Cloud Edge / External Reverse Proxy / Public Gateway | AWS EC2 Public Subnet / IGW / CloudFront |

---

## 🎓 Mapeamento Didático: Home Lab vs. AWS Cloud Practitioner

Para fixação de conceitos exigidos no exame **AWS CLF-C02**, os componentes deste lab correlacionam-se da seguinte forma com os serviços gerenciados da AWS:

| Conceito / Componente do Lab | Serviço / Conceito AWS Equivalente | Descrição Prática |
| :--- | :--- | :--- |
| **Control Node (WSL2)** | **AWS Cloud9 / AWS CLI** | Ponto central de administração de infraestrutura via código. |
| **Nitro (AZ-1) vs HP (AZ-2)** | **AWS Availability Zones (AZs)** | Isolação de falha física entre diferentes máquinas na mesma LAN/WAN. |
| **Dell Vostro (NFS/MinIO)** | **AWS S3 / AWS EFS** | Armazenamento de arquivos legados (NFS) e em blocos/objetos (MinIO/S3). |
| **Túnel WireGuard** | **AWS Site-to-Site VPN / Direct Connect** | Conexão segura e criptografada entre a rede local e a nuvem. |
| **OCI Compute Instance** | **AWS EC2 (Elastic Compute Cloud)** | Instâncias virtuais dinâmicas pagas por consumo (ou Free Tier). |
| **Nginx Reverse Proxy (OCI)** | **AWS Application Load Balancer / CloudFront** | Distribuição de tráfego de entrada e terminação SSL/TLS. |
| **Ansible Playbooks** | **AWS Systems Manager (SSM) / CloudFormation** | Automação de configurações e gerenciamento de estado dos nós. |
| **Terraform Modules** | **AWS CloudFormation / HashiCorp Terraform** | Provisionamento declarativo de recursos de infraestrutura. |
| **Pi-hole / Unbound** | **Amazon Route 53** | Resolução de nomes interna e externa com políticas de roteamento. |

---

## 📂 Estrutura do Repositório

```text
hybrid-cloud-homelab/
├── README.md
├── .gitignore
├── docs/
│   ├── adr/
│   │   └── 001-wsl2-control-node.md
│   ├── architecture/
│   └── aws-mapping/
├── terraform/
│   ├── environments/
│   │   ├── cloud-oci/
│   │   └── local-proxmox/
│   └── modules/
├── ansible/
│   ├── inventory/
│   │   └── hosts.ini.example
│   ├── playbooks/
│   └── roles/
└── scripts/
    └── setup-control-node.sh


    📋 Architecture Decision Records (ADRs)
Decisões de arquitetura tomadas neste projeto são documentadas no padrão ADR:

ADR 001: Adocao do WSL2 Ubuntu no Acer Nitro 5 como Control Node Unificado


🛡️ Segurança e Boas Práticas
Gestão de Segredos: Nenhum arquivo com extensão .pem, .key, id_rsa, .tfstate ou contendo senhas/tokens deve ser commitado no repositório.
Princípio do Menor Privilégio: Acesso aos nós feito exclusivamente via chaves SSH ed25519 com senhas de proteção (passphrase).
Isolamento de Estado: O estado do Terraform (.tfstate) deve permanecer local ou em bucket S3/OCI protegido e nunca enviado ao GitHub.
