# ADR 004: Adoção de Red Hat Enterprise Linux (RHEL 9) como Segundo Template Cloud-Init

* **Status:** Aceito
* **Data:** 2026-12-09
* **Contexto:** Padronização Multi-Distro, Administração Enterprise Linux e Base para Hiperconvergência (KVM/AHV)

## Contexto

Até o momento, o provisionamento automatizado no hypervisor **Proxmox VE** utilizava exclusivamente imagens baseadas em Debian/Ubuntu (Template `9000` — Ubuntu 24.04 LTS). Em ambientes corporativos de nuvem híbrida, datacenters e plataformas hiperconvergentes baseadas em KVM (como Nutanix AHV), sistemas da família **Red Hat Enterprise Linux (RHEL)** representam o padrão de mercado para cargas críticas.

## Decisão

Utilizar o **Red Hat Image Builder** (via *Red Hat Developer Subscription for Individuals*) para construir uma imagem customizada `x86_64` (`.qcow2`) do **RHEL 9** já equipada com `qemu-guest-agent`, configurá-la no Proxmox VE com tipo de CPU `host` e convertê-la no **Template Cloud-Init `9001`**.

## Consequências

### Positivas
* **Portfólio Multi-Distro Real:** Capacidade de gerenciar e automatizar tanto sistemas baseados em Debian (`apt`, `ufw`, AppArmor) quanto sistemas Enterprise Linux (`dnf`, `firewalld`, `SELinux`, `nmcli`, `subscription-manager`).
* **Preparação para Ambientes Hiperconvergentes e Cloud:** Experiência prática com imagens `.qcow2`, registro de assinaturas e hardening compatível com padrões corporativos.
* **Agilidade de Provisionamento:** Clonagem de instâncias RHEL 9 prontas para uso em segundos ao lado dos templates Ubuntu.

### Negativas e Mitigações
* **Exigência de Instruções de CPU Modernas (`x86-64-v2`):** O RHEL 9 exige suporte a instruções específicas do processador físico para inicializar. *Mitigação:* Configurar explicitamente `--cpu host` nos templates e VMs RHEL 9 no Proxmox VE.
* **Gerenciamento de Assinatura:** Repositórios oficiais exigem vínculo com a conta Red Hat Developer (limite de até 16 sistemas individuais). *Mitigação:* Manter registro controlado nas VMs ativas e remover o registro (`subscription-manager unregister`) antes de destruir instâncias de teste.
