# Resumo sobre a OCI

## Open Container Initiative (OCI)

A **Open Container Initiative (OCI)** é uma estrutura de governança aberta e leve, criada sob a Linux Foundation, com o propósito de estabelecer padrões abertos na indústria para formatos de containers e runtimes. A OCI foi lançada em 22 de junho de 2015 por Docker, CoreOS e outros líderes da indústria de containers.

Atualmente, a OCI contém três especificações principais:

* **Runtime Specification (runtime-spec):** Define como executar um "filesystem bundle" que é descompactado em disco. Ele estabelece como o ambiente deve ser configurado para que o container seja iniciado, incluindo requisitos como cgroups, namespaces, configurações de dispositivos e permissões.
* **Image Specification (image-spec):** Define como criar uma imagem OCI, que inclui o manifesto da imagem, a serialização do sistema de arquivos (camadas) e as configurações da imagem. O manifesto da imagem contém metadados sobre o conteúdo e dependências da imagem, enquanto a configuração inclui informações como comandos de execução, variáveis de ambiente e outras configurações necessárias para iniciar o container.
* **Distribution Specification (distribution-spec):** Introduzida em 2020, padroniza a API para distribuição de imagens de container. Essa especificação é projetada para ser genérica o suficiente para ser usada como um mecanismo de distribuição para qualquer tipo de conteúdo, permitindo que imagens de container sejam facilmente armazenadas e recuperadas de registros, como o Docker Hub.

---

O Docker doou seu formato de container e runtime, o **runC**, para servir como a base desse esforço. Mais informações sobre os projetos da OCI podem ser encontradas no repositório oficial: https://github.com/opencontainers.

A Docker desenvolveu originalmente o **runc** e, em 2015, doou-o para a Open Container Initiative (OCI) (Docker).

O runc é uma ferramenta de linha de comando que serve como runtime para containers, permitindo a criação e execução de containers de acordo com as especificações da OCI (GitHub).

Após a doação, o runc tornou-se a implementação de referência da especificação de runtime da OCI, desempenhando um papel crucial na padronização e interoperabilidade de containers no ecossistema de computação em nuvem (Wikipedia).

A Docker doou o **Docker Distribution**, também conhecido como Docker Registry, para a Cloud Native Computing Foundation (CNCF). Este projeto, agora chamado simplesmente de "Distribution", fornece uma implementação de registro de código aberto para armazenamento e distribuição de imagens de containers e outros conteúdos, seguindo a especificação de distribuição da OCI.