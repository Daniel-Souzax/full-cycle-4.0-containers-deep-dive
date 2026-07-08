# Referências e Materiais Adicionais

## 📚 Principais Referências

Para aprofundar seu conhecimento e verificar as informações apresentadas no guia, consulte as seguintes fontes oficiais:

* **[Open Containers Initiative (OCI) - runc](https://github.com/opencontainers/runc)**: Página oficial do `runc`, a ferramenta de baixo nível usada para executar containers seguindo o padrão OCI.
* **[Docker Documentation](https://docs.docker.com/)**: Documentação oficial do Docker, abrangendo desde a instalação até o gerenciamento de imagens e containers.
* **[containerd Documentation](https://containerd.io/docs/)**: Documentação oficial do `containerd`, descrevendo o gerenciamento do ciclo de vida de containers e o uso do CLI `ctr`.
* **[Linux Filesystem Hierarchy - tmpfs](https://man7.org/linux/man-pages/man5/tmpfs.5.html)**: Manual oficial detalhando o funcionamento do `tmpfs` para diretórios temporários em memória.
* **[Linux Kernel Documentation - procfs](https://www.kernel.org/doc/Documentation/filesystems/proc.txt)**: Documentação técnica do Kernel sobre o sistema de arquivos `/proc` e a telemetria de processos.
* **[Linux Kernel Documentation - sysfs](https://www.kernel.org/doc/html/latest/filesystems/sysfs.html)**: Informações sobre o `sysfs` e como o Kernel expõe a árvore estruturada de dispositivos de hardware.
* **[cgroups - Control Groups](https://man7.org/linux/man-pages/man7/cgroups.7.html)**: Manual oficial do Linux explicando o funcionamento dos Grupos de Controle para limitação de recursos.
* **[POSIX Message Queues (mqueue)](https://man7.org/linux/man-pages/man7/mq_overview.7.html)**: Visão geral das filas de mensagens do sistema usadas para comunicação entre processos (IPC).

---

## 🔍 Referências Adicionais com Maior Especificidade

### 🏗️ Introdução e Conceitos de Containers

* **[Docker](https://www.docker.com/)**: Site da plataforma que popularizou o uso de containers no mercado global.
* **[Kubernetes](https://kubernetes.io/)**: A principal plataforma de orquestração de containers para larga escala do ecossistema Cloud Native.
* **[O que são Containers? (Red Hat)](https://www.redhat.com/pt-br/topics/containers/what-are-linux-containers)**: Um guia didático e conceitual explicando a tecnologia sob a perspectiva do Linux.

### 🛡️ Namespaces e Isolamento de Recursos

* **[Namespaces Linux (Man Pages)](https://man7.org/linux/man-pages/man7/namespaces.7.html)**: Documentação técnica detalhando os tipos de isolamento (PID, NET, MNT, etc.).
* **[Visão Geral de Namespaces (LWN.net)](https://lwn.net/Articles/531114/)**: Série histórica de artigos com exemplos práticos sobre o funcionamento interno dos Namespaces.

### 📊 Cgroups e Controle de Recursos

* **[Documentação do Kernel sobre Cgroups v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)**: O guia oficial do Kernel Linux para a versão moderna e unificada dos Control Groups.
* **[Introdução aos Cgroups (Linux.com)](https://www.linux.com/topic/desktop/introduction-cgroups/)**: Tutorial prático sobre como interagir e limitar recursos via linha de comando.

### 🛠️ Criação Manual e Precursores

* **[Artigo sobre Criação Manual de Containers (Medium)](https://medium.com/@teddyking/linux-containers-lxc-101-part-1-31961a90e971)**: Um passo a passo que destrincha a criação de containers "na unha" usando primitivos do Linux.
* **[Site Oficial do LXC](https://linuxcontainers.org/)**: Home page do projeto *Linux Containers*, o precursor da era moderna dos containers.
* **[Tutorial LXC - Primeiros Passos](https://linuxcontainers.org/lxc/getting-started/)**: Guia prático para iniciar e gerenciar containers baseados em LXC.

### 📐 Padronização e Governança (OCI e CNCF)

* **[Site Oficial da OCI](https://opencontainers.org/)**: Página da iniciativa responsável pelos padrões abertos de runtime e imagem.
* **[Especificações da OCI (GitHub)](https://github.com/opencontainers/)**: Repositórios contendo as definições estritas das especificações técnicas de runtime.
* **[CNCF (Cloud Native Computing Foundation)](https://www.cncf.io/)**: Fundação que hospeda e fomenta os principais projetos de infraestrutura em nuvem do mundo.

### 🗄️ Man Pages dos Sistemas de Arquivos Virtuais

Se precisar realizar consultas rápidas de sintaxe e flags de montagem no terminal:

* **[`tmpfs` Manual](https://www.google.com/search?q=%5Bhttps://man7.org/linux/man-pages/man5/tmpfs.5.html%5D(https://man7.org/linux/man-pages/man5/tmpfs.5.html))**
* **[`proc` Manual](https://www.google.com/search?q=%5Bhttps://man7.org/linux/man-pages/man5/proc.5.html%5D(https://man7.org/linux/man-pages/man5/proc.5.html))**
* **[`sysfs` Manual](https://www.google.com/search?q=%5Bhttps://man7.org/linux/man-pages/man5/sysfs.5.html%5D(https://man7.org/linux/man-pages/man5/sysfs.5.html))**
* **[`mqueue` Manual](https://www.google.com/search?q=%5Bhttps://man7.org/linux/man-pages/man7/mq_overview.7.html%5D(https://man7.org/linux/man-pages/man7/mq_overview.7.html))**
* **[`debugfs` Kernel Doc](https://www.google.com/search?q=%5Bhttps://www.kernel.org/doc/Documentation/filesystems/debugfs.txt%5D(https://www.kernel.org/doc/Documentation/filesystems/debugfs.txt))**

### ⚙️ Outros Runtimes de Container

* **[containerd](https://containerd.io/)**: O runtime de alto nível amplamente integrado ao ecossistema Kubernetes.
* **[runc GitHub](https://github.com/opencontainers/runc)**: Repositório de código do executor padrão da OCI.
* **[CRI-O](https://cri-o.io/)**: Runtime leve de alto nível projetado especificamente como uma implementação da *Container Runtime Interface* (CRI) do Kubernetes.
* **[Podman](https://podman.io/)**: Motor de container *daemonless* e focado em segurança, excelente alternativa ao Docker para ambientes locais e de desenvolvimento.