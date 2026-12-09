# ADR 004: Adoção de Red Hat Enterprise Linux (RHEL 9) como Segundo Template Cloud-Init

* **Status:** Aceito
* **Data:** 2026-12-09
* **Contexto:** Padronização Multi-Distro, Contêineres Rootless (Podman) e Base Enterprise Linux

## Contexto

Até o momento, o provisionamento automatizado no hypervisor **Proxmox VE** utilizava exclusivamente imagens baseadas em Debian/Ubuntu (Template `9000` — Ubuntu 24.04 LTS). Em ambientes corporativos de nuvem híbrida, datacenters e plataformas hiperconvergentes baseadas em KVM, sistemas da família **Red Hat Enterprise Linux (RHEL)** representam o padrão de mercado para cargas críticas.

## Decisão

Utilizar o **Red Hat Image Builder** (via *Red Hat Developer Subscription for Individuals*) para construir uma imagem customizada `x86_64` (`.qcow2`) do **RHEL 9** equipada com `qemu-guest-agent`, configurá-la no Proxmox VE com tipo de CPU `host` e convertê-la no **Template Cloud-Init `9001`**.

Além disso, padronizar a operação de cargas conteinerizadas e administração visual nesse ecossistema utilizando:
* **Podman Rootless + UBI 9:** Execução de contêineres sem daemon central e sem privilégios de `root`, aplicando contextos de segurança **SELinux** (`:Z`) em volumes persistentes.
* **RHEL Web Console (Cockpit):** Interface web nativa na porta `9090` para observabilidade de recursos, logs do `systemd` e gerenciamento visual de contêineres Podman.

## Consequências

### Positivas
* **Portfólio Multi-Distro Real:** Domínio prático tanto de sistemas Debian/Ubuntu (`apt`, `ufw`, AppArmor, Docker) quanto de Enterprise Linux (`dnf`, `firewalld`, `SELinux`, `subscription-manager`, Podman).
* **Segurança por Padrão:** Isolamento reforçado com SELinux em modo `Enforcing` e execução de contêineres em espaço de usuário comum.
* **Agilidade de Provisionamento:** Clonagem de instâncias RHEL 9 prontas para uso ao lado dos templates Ubuntu.

### Negativas e Mitigações
* **Exigência de Instruções de CPU Modernas (`x86-64-v2`):** O RHEL 9 exige suporte a instruções específicas do processador físico para inicializar. *Mitigação:* Configurar explicitamente `--cpu host` nos templates e VMs RHEL 9 no Proxmox VE.
* **Gerenciamento de Assinatura:** Repositórios oficiais exigem vínculo com a conta Red Hat Developer (limite de até 16 sistemas individuais). *Mitigação:* Manter registro controlado apenas nas VMs ativas e desvincular (`subscription-manager unregister`) antes de remover instâncias temporárias.
