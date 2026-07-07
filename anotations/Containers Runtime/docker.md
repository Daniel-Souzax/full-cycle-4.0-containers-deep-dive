# Container Runtimes - Docker

* Criado em 2013 por uma empresa chamada dotCloud (PaaS) para uso interno
* Docker Engine passou a ser Open Source
* Com a popularização da ferramenta, a dotCloud foi renomeada para Docker Inc.
* Docker CE / Engine é diferente do Docker Desktop (produto da Docker Inc.)
* Docker utiliza os recursos do Linux e outros componentes
    * Ferramenta 360: gerenciamento de containers, rede e disco, além da criação e build de imagens
    * Trabalha no formato cliente-servidor
        * Daemon que faz o gerenciamento de todos os containers
        * Client que faz chamadas para o daemon
        * Daemon acaba se tornando um ponto único de falha (SPoF)
            * Root vs rootless


# Observações sobre Docker Inc.

* Docker possui a Docker Inc. com foco total no aprimoramento do Docker CE e Docker Desktop
* Docker Inc. a cada dia constrói um ecossistema em volta do Docker e no mundo dos containers para facilitar a vida do desenvolvedor, comprando empresas e projetos.
    * Docker Desktop
    * Docker Hub
    * Docker Build Cloud
    * Docker Scout
    * Docker AI
    * InfoSiftr - Docker Hub / Docker Verified Publisher
    * Tilt - Gerenciamento de ambientes de desenvolvimento para aplicações / microsserviços que rodam em Kubernetes
    * AtomicJar - Testcontainers / Cloud / Testcontainers Desktop
    * Mutagen.io - Synchronized file shares