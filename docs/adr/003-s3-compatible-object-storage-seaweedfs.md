# ADR 003: Armazenamento de Objetos Compatível com S3 via SeaweedFS no Home Lab

* **Status:** Aceito
* **Data:** 2026-11-19
* **Contexto:** Object Storage Local, Prática AWS S3 e Compartilhamento em Sessões de Estudo

## Contexto

Nos estudos da certificação **AWS Cloud Practitioner** na Escola da Nuvem, o **Amazon S3** é um dos serviços centrais de armazenamento de objetos (buckets, objetos, upload/download e sincronização via **AWS CLI**).

Na VM `104` (IP `192.168.1.25`) hospedada no **Dell Vostro 3486** (`192.168.1.10`), o ambiente dispõe de armazenamento local de ~30 GB e Docker, permitindo testar comandos `aws s3` (`mb`, `ls`, `cp`, `sync`, `rm`) e compartilhar buckets de teste temporariamente durante sessões práticas com colegas da turma.

## Decisão

Utilizar o **SeaweedFS** (`chrislusf/seaweedfs`) em contêiner Docker na VM `104` expondo a API compatível com S3 na porta `8333`, apoiado por interface auxiliar em contêiner para inspeção local e acesso temporário sob demanda via túnel durante sessões de estudo:
* **API S3 (`8333`):** Permite que alunos e o laboratório testem comandos reais da **AWS CLI** (`aws --endpoint-url ... s3 ...`) apontando para buckets de estudo (ex.: `bucket-escola-nuvem`).
* **Sessões Temporárias e Higiene de Repositório:** Exposição pontual apenas durante práticas de estudo, com encerramento após o uso e manutenção de credenciais/segredos fora do Git (via `.gitignore` e placeholders).

## Consequências

### Positivas
* **Compatibilidade com AWS CLI:** Permite praticar comandos `aws s3` reais sem depender de conta AWS paga para testes locais de objetos.
* **Isolamento no Lab:** Fica contido na VM `104` (`192.168.1.25`) no nó Vostro, preservando os demais serviços e VMs do laboratório.
* **Valor de Portfólio:** Demonstra capacidade de adaptar ferramentas open-source compatíveis com APIs de nuvem para resolver cenários reais de estudo e colaboração.

### Negativas e Mitigações
* **Semântica e Recursos Parciais vs. AWS S3 Real:** Nem todo recurso avançado ou comportamento do Amazon S3 nativo existe de forma idêntica. *Mitigação:* Focar em operações essenciais (`mb`, `ls`, `cp`, `sync`, `rm`) e complementar com os laboratórios oficiais do curso.
* **Ciclo Temporário de Exposição e Componentes Auxiliares:** Túneis temporários mudam de endereço e componentes auxiliares não devem ficar expostos indefinidamente. *Mitigação:* Encerrar túneis ao fim de cada sessão de estudo e manter senhas/tokens reais fora do repositório.
