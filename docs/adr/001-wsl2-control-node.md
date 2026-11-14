# ADR 001: Adoção do WSL2 (Ubuntu 24.04 LTS) no Windows 11 como Control Node Unificado

* **Status:** Aceito
* **Data:** 2024-03-30
* **Autor:** <span type="placeholder" placeholder-type="person"></span>
* **Decisores:** Arquiteto do Home Lab / Administrador de Infraestrutura

---

## 1. Contexto

O projeto **Hybrid Cloud Home Lab** exige uma estação de trabalho capaz de orquestrar a infraestrutura local (Proxmox VE, Hyper-V, Ubuntu Bare-Metal) e os recursos em nuvem (Oracle Cloud / AWS). O computador de uso pessoal/trabalho principal disponível é um notebook **Acer Nitro 5**, rodando nativamente o **Windows 11 Home/Pro**.

Para executar ferramentas essenciais de Infraestrutura como Código (IaC) e Gerenciamento de Configuração — tais como **Ansible**, **Terraform**, **OpenSSH CLI**, **Docker**, **kubectl** e **Git** —, é recomendável utilizar um ambiente baseado em Linux POSIX nativo. 

O Ansible, por exemplo, possui limitações de execução nativa quando rodado diretamente no ambiente Windows (cmd/PowerShell).

As opções consideradas para o Control Node foram:
1. Instalação de Dual-Boot (Windows 11 + Ubuntu Server/Desktop nativo).
2. Utilização de uma Máquina Virtual dedicada no Hyper-V ou VMware Workstation.
3. Utilização do **Windows Subsystem for Linux 2 (WSL2)** rodando a distribuição Ubuntu 24.04 LTS.

---

## 2. Decisão

Decidiu-se adotar o **WSL2 com Ubuntu 24.04 LTS** rodando sobre o **Windows 11 no Acer Nitro 5** como o **Control Node oficial e unificado** de todo o Home Lab.

O WSL2 proverá o ambiente CLI completo onde serão instalados:
* Terraform CLI
* Ansible Core / Ansible Playbooks
* AWS CLI v2 / OCI CLI
* Git (com chaves SSH vinculadas à conta do GitHub)
* OpenSSH Client

---

## 3. Justificativa

1. **Performance e Integração Syscall:** O WSL2 utiliza um kernel Linux real sobre a arquitetura do hypervisor leve da Microsoft, oferecendo desempenho quase nativo para chamadas de sistema I/O e execução de scripts Bash/Ansible.
2. **Produtividade Sem Dual-Boot:** Permite manter a produtividade do Windows 11 (suporte a hardware, GPUs, softwares do dia a dia) sem a necessidade de reiniciar o sistema para alternar de ambiente.
3. **Integração Nativa com o VS Code:** O suporte à extensão `VS Code Remote - WSL` permite desenvolver arquivos `.tf` e `.yml` com autocompletion, syntax highlighting e terminal Linux integrado com latência zero.
4. **Eficiência de Recursos:** Ao contrário de uma VM fixa no Hyper-V/VMware que reserva memória RAM permanentemente, a memória alocada no WSL2 é dinâmica e pode ser limitada via `.wslconfig`.

---

## 4. Consequências

### Positivas
* **Ambiente Padronizado:** Todos os playbooks do Ansible e comandos do Terraform rodarão sob um ambiente POSIX puro.
* **Segurança de Credenciais:** As chaves de acesso SSH e tokens de Cloud ficam isolados dentro do ecossistema de arquivos do WSL2 (`~/.ssh`), evitando exposição no filesystem do Windows.
* **Agilidade no Desenvolvimento:** Integração direta do Git com repositórios remotos diretamente pela CLI do Linux.

### Negativas / Mitigações
* **Networking de Loopback:** O IP interno da interface de rede do WSL2 muda a cada reinicialização do Windows.
  * *Mitigação:* As conexões para a infraestrutura do lab serão feitas utilizando endereços de IP estáticos dos nós de destino (`192.168.x.x` ou IPs públicos via WireGuard), tornando o IP de origem do WSL2 irrelevante.
* **Consumo de RAM Excessivo (vmmem):** O processo de virtualização do WSL2 pode consumir muita memória se não limitado.
  * *Mitigação:* Criação do arquivo `C:\Users\<Usuario>\.wslconfig` limitando o uso de memória do WSL2 a no máximo 6GB ou 8GB de RAM.

---

## 5. Referências e AWS Cloud Practitioner Mapping

* **AWS Concept Equivalent:** Esta decisão reflete o uso do **AWS Cloud9** ou de uma **EC2 Bastion Host / Admin Instance** na AWS, onde administradores centralizam os scripts de automação sem depender de suas máquinas locais heterogêneas.