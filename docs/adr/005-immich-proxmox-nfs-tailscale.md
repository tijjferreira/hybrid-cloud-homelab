# ADR-005: Galeria Immich com HD Externo NTFS via NFS no Proxmox e Acesso Remoto via Tailscale

- **Status:** Aceito / Em implantação
- **Data:** 2026-12-11
- **Contexto:** Homelab híbrido no Proxmox VE (`pve`) com VM Ubuntu (`fotos-immich`, IP local `192.168.1.21`), acervo fotográfico em HD externo NTFS e necessidade de acesso remoto para outros dispositivos/usuários sem expor portas na internet.

## Contexto e Requisitos

- **Computação e aplicação:** VM Ubuntu na rede local (`192.168.1.21`) com 5 GB de RAM, 4 vCPUs, disco virtual interno (`scsi0`) de ~37,2 GiB (~9,4 GiB utilizados durante a geração inicial de miniaturas) e `swap` configurado para absorver picos de indexação, geração de miniaturas e processamento de reconhecimento facial (`immich-machine-learning`).
- **Armazenamento de origem:** HD externo NTFS montado no host Proxmox em `/mnt/fotos-hd` em modo somente leitura (`ro`) e exportado via NFS para a VM, contendo diretórios de fotos (como `imagens jr`, `imagens jr Organizadas` e `FOTOS JA ORGANIZADAS`) além de pastas do sistema Windows (`$RECYCLE.BIN`, `System Volume Information`).
- **Acesso remoto:** Necessidade de acessar o Immich na porta `2283` fora da rede local, incluindo cenários com outros dispositivos ou outras contas, com `ufw` inativo na VM e serviço `tailscaled` ativo na conta `ti.jjferreira@` (`100.101.211.81`, relay `derp-11 (sao)`).

## Decisão

1. **Montagem NTFS somente leitura + NFS + External Libraries:** Montar o HD externo NTFS no host Proxmox em `/mnt/fotos-hd` como somente leitura (`ro`), exportar via NFS para a VM e consumir as pastas de fotos no Immich por meio de **Bibliotecas Externas** (`External Libraries`), em vez de copiar ou duplicar o acervo original para o disco interno da VM.
2. **Isolamento de uploads e backups (`UPLOAD_LOCATION`):** Manter o armazenamento interno da VM (ou um destino dedicado com permissão de escrita via `UPLOAD_LOCATION` no `.env`) para dados gerados pelo Immich (banco, miniaturas, cache e eventuais uploads), evitando apontar `UPLOAD_LOCATION` para `/mnt/fotos-hd` montado em `ro`.
3. **Acesso remoto via Tailscale na porta `2283`:** Utilizar o IP Tailscale da VM (`100.101.211.81:2283`) sobre a rede privada do Tailscale — com compartilhamento do nó quando acessado por outra conta e contas individuais no Immich — em vez de abrir portas no roteador doméstico.

## Consequências

### Positivas
- **Integridade do acervo:** O modo somente leitura (`ro`) protege os arquivos originais do HD externo NTFS contra alterações ou exclusões acidentais durante a indexação e o uso da galeria.
- **Menor consumo de disco na VM:** As fotos do HD externo não são duplicadas no disco de ~37,2 GiB da VM; apenas miniaturas, índices e dados internos/uploads ocupam espaço lá dentro.
- **Acesso remoto sem port forwarding:** O tráfego remoto trafega pela malha do Tailscale sem expor a porta `2283` diretamente na internet.

### Trade-offs e Riscos
- **Latência e concorrência de recursos:** A leitura via NFS sobre HD externo NTFS somada à geração de miniaturas e reconhecimento facial em uma VM de 5 GB de RAM pode tornar a varredura inicial mais lenta ou exigir ajuste de concorrência nas filas de tarefas.
- **Dependência do estado de rede/compartilhamento no Tailscale:** Mesmo com `tailscaled` rodando e a porta `2283` em `LISTEN` na VM, falhas de acesso remoto ocorrem se o cliente não estiver conectado ao Tailscale, usar o IP local (`192.168.1.21`) fora da LAN ou não tiver o nó `fotos-immich` compartilhado na conta remota.
- **Limite de espaço interno para uploads/backups:** Como o disco da VM tem ~37,2 GiB totais, envios pesados pelo app ou backups locais exigem monitoramento de espaço, expansão do disco virtual ou configuração de `UPLOAD_LOCATION` / rotina de backup em destino com escrita adequado.

## Referência Operacional Rápida

- **Serviço e porta do Immich:** `ss -tulpn | grep 2283` e `curl -I -s http://127.0.0.1:2283 | head -n 5`
- **Status e IP do Tailscale:** `systemctl is-active tailscaled`, `tailscale status` e `tailscale ip -4`
- **Navegação em pastas com espaços no terminal:** `cd "imagens jr Organizadas"` ou `cd ..`
