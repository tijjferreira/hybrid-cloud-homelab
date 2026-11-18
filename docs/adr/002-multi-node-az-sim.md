# ADR 002: Simulação de Zonas de Disponibilidade (Multi-AZ) com Proxmox VE Bare-Metal

* **Status:** Aceito
* **Data:** 2026-11-18
* **Contexto:** Topologia de Compute Nodes e Alta Disponibilidade Local

## Contexto

Um dos pilares centrais da arquitetura em nuvem (estudado na certificação **AWS Cloud Practitioner**) é o desenho para **Alta Disponibilidade (HA)** e **Tolerância a Falhas**, distribuindo cargas de trabalho em múltiplas **Zonas de Disponibilidade (Availability Zones - AZs)** isoladas fisicamente dentro de uma mesma Região.

Executar todas as máquinas virtuais em um único servidor físico cria um Ponto Único de Falha (SPOF — *Single Point of Failure*). O laboratório dispõe de dois notebooks dedicados com especificações distintas:
* **Dell Vostro 3486:** Intel Core i5 (7ª geração), 16GB RAM, SSD 256GB.
* **HP EliteBook 2560p:** Intel Core i5 vPro (2ª geração), 8GB RAM, SSD 120GB.

## Decisão

Instalar o hypervisor bare-metal **Proxmox VE** (base Debian 13 Trixie / repositório `pve-no-subscription`) em ambos os notebooks físicos, operando como nós independentes conectados via Ethernet cabeada à rede local e gerenciados centralmente pelo Control Node via SSH (chaves Ed25519) e **Ansible**:
* **Compute Node 01 (`az1_servers`):** Dell Vostro 3486 — dedicado a workloads principais (VMs de aplicação, bancos de dados e object storage MinIO).
* **Compute Node 02 (`az2_servers`):** HP EliteBook 2560p — dedicado a réplicas de failover, balanceamento de carga e stack de observabilidade.

## Consequências

### Positivas
* **Isolamento Físico Real (Multi-AZ):** Falhas de hardware, reinicializações ou manutenções em um nó não interrompem os serviços hospedados no segundo nó.
* **Resiliência Energética Nativa (UPS):** Por serem notebooks com baterias funcionais, ambos os nós possuem proteção nativa contra oscilações e quedas rápidas de energia elétrica.
* **Baixo Consumo e Operação Headless:** Configuração de `HandleLidSwitch=ignore` no `systemd-logind` permite operar ambos com as tampas fechadas, reduzindo consumo energético e ruído.
* **Automação Unificada:** Ambos os servidores respondem aos mesmos playbooks idempotentes do Ansible a partir de grupos distintos no inventário (`[az1_servers]` e `[az2_servers]`).

### Negativas e Mitigações
* **Hardware Heterogêneo:** Diferença de geração de CPU e capacidade de RAM (16GB vs. 8GB) impede migração ao vivo (*Live Migration*) irrestrita de VMs pesadas entre os nós. *Mitigação:* Manter nós desacoplados (sem cluster Corosync obrigatório) e realizar alta disponibilidade na camada de aplicação via Load Balancer (Nginx/HAProxy) e IaC (Terraform).
* **Armazenamento Local Isolado:** Não há storage compartilhado (SAN/NAS) dedicado entre os notebooks. *Mitigação:* Utilizar backups agendados e armazenamento compatível com S3 (MinIO) para persistência de dados entre os nós.
