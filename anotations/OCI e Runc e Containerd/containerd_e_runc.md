# Principais tópicos sobre containerd e runc

## Containerd e runC

O **containerd** é um runtime de container de nível mais baixo que gerencia o ciclo de vida dos containers, incluindo a execução, pausa, parada e remoção dos containers. Ele é um projeto separado, originalmente parte do Docker, mas agora é um componente independente mantido pela Cloud Native Computing Foundation (CNCF).

* **Relação entre Docker e containerd:** O Docker utiliza o containerd como um de seus componentes fundamentais para gerenciar containers de forma eficiente. A arquitetura do Docker é construída sobre o containerd, que por sua vez utiliza o runc (compatível com OCI) para criar e executar containers no nível do sistema. O Docker CLI e o Docker Daemon comunicam-se com o containerd para realizar operações de alto nível, como a criação de novos containers ou a execução de comandos neles.
* **Benefícios do containerd:** Separar o containerd como um projeto independente trouxe maior modularidade e flexibilidade ao ecossistema de containers. Outras ferramentas e orquestradores, como o Kubernetes, também usam o containerd como runtime padrão devido à sua eficiência e aderência aos padrões OCI.

### Os principais componentes do containerd incluem:

* **Daemon Principal:** O serviço central que coordena todas as operações relacionadas aos containers, funcionando como um servidor gRPC para gerenciar o ciclo de vida dos containers (GitHub).
* **Cliente:** Uma interface que permite aos usuários interagir com o daemon do containerd, enviando comandos e recebendo respostas para operações como criação, execução e gerenciamento de containers (GitHub).
* **Armazenamento de Imagens:** Gerencia o download, armazenamento e distribuição de imagens de containers, garantindo que as imagens necessárias estejam disponíveis para a execução dos containers (containerd).
* **Execução de Containers:** Responsável por iniciar e supervisionar a execução dos containers, assegurando que eles operem conforme esperado (containerd).
* **Network Primitives:** Fornece funcionalidades para a criação, modificação e exclusão de interfaces de rede, permitindo que os containers se conectem a redes conforme necessário (containerd).
* **Plugin CRI (Container Runtime Interface):** Implementa a interface de runtime de containers para Kubernetes, permitindo que o containerd seja utilizado como runtime em ambientes Kubernetes (GitHub).

---

## Como containerd e runc trabalham em conjunto

O containerd e o runc trabalham em conjunto para criar e gerenciar containers no Docker e outros sistemas de containerização que seguem o padrão OCI.

1. Quando você executa um comando como `docker run`, a Docker CLI se comunica com o Docker Daemon para requisitar a criação de um novo container.
2. O Docker Daemon então se comunica com o containerd para gerenciar o ciclo de vida do container.
3. O containerd utiliza o runc para efetivamente criar o container, aplicando todas as configurações de isolamento, como *namespaces* e *cgroups*.
4. O runc cria o processo isolado e configura os *namespaces* e *cgroups* conforme definido pelas especificações da OCI. Ele executa o processo inicial dentro do container (por exemplo, `/bin/sh` ou qualquer comando especificado).
5. Uma vez que o container está em execução, o containerd continua monitorando o seu estado e permitindo que comandos, como pausa, retome e pare, sejam executados através da API gRPC.

> **Resumo:**
> O containerd age como um supervisor de containers, enquanto o runc é o responsável pela criação real do container e pelo isolamento de recursos. O containerd lida com a lógica de alto nível, como a comunicação com a CLI e a gestão do ciclo de vida dos containers, enquanto o runc é a ferramenta que faz a criação do ambiente isolado, garantindo que todos os requisitos da OCI sejam respeitados.

---

## Diferença entre containerd e Docker Daemon

* **Docker Daemon:** O Docker Daemon (`dockerd`) é o processo principal que coordena todas as operações relacionadas ao Docker. Ele recebe comandos da Docker CLI, interage com o containerd e gerencia as imagens, containers, redes e volumes. O Docker Daemon é responsável por fornecer a interface de alto nível para os desenvolvedores e operadores que utilizam o Docker para gerenciar containers de maneira fácil.
* **containerd:** O containerd é um runtime de container de nível mais baixo que se encarrega do ciclo de vida dos containers, incluindo execução, pausa, reinício e remoção dos containers. O containerd foi criado para ser uma ferramenta modular e independente, que pode ser utilizada por outros orquestradores de container como o Kubernetes. Ele é responsável por se comunicar diretamente com o runc para a criação de containers, enquanto o Docker Daemon está mais focado em fornecer uma interface de alto nível e funcionalidades de gerenciamento.
* **Relação entre containerd e Docker Daemon:** O Docker Daemon é construído sobre o containerd. Quando você executa um comando Docker, o Docker Daemon delega operações relacionadas aos containers para o containerd, que, por sua vez, usa o runc para efetivamente criar e executar o container. Assim, o Docker Daemon serve como uma camada de orquestração e abstração, enquanto o containerd realiza as operações de nível mais baixo.

> **Resumo:**
> O Docker Daemon fornece uma interface de alto nível para o gerenciamento de containers, enquanto o containerd é responsável pela execução direta e pelo gerenciamento do ciclo de vida dos containers. O Docker Daemon utiliza o containerd como um de seus componentes internos para facilitar a criação e manutenção dos containers.

---

## Sobre o runC

O **runc** é o runtime de containers de baixo nível que segue as especificações da Open Container Initiative (OCI), garantindo que qualquer container criado com runc esteja de acordo com os padrões definidos para portabilidade e interoperabilidade entre ferramentas de container.

* **Função do runc:** O runc é responsável pela criação e execução dos containers no nível mais baixo do sistema. Ele utiliza funcionalidades do kernel Linux, como *namespaces* e *cgroups*, para criar um ambiente isolado e controlado onde um container é executado. O runc é responsável por aplicar as configurações de isolamento, definir limites de recursos e iniciar o processo principal dentro do container.
* **Como o runc Trabalha:** Quando o comando para criar um container é passado pelo containerd, o runc lê o arquivo de configuração gerado, que define detalhes como os *namespaces*, *cgroups*, dispositivos, variáveis de ambiente, entre outros. A partir dessa configuração, o runc cria um processo isolado que será o container. O runc não gerencia o ciclo de vida dos containers após a sua criação, sendo essa função do containerd.
* **OCI e runc:** Por ser compatível com as especificações da OCI, o runc garante que o formato do container e as práticas de execução sejam padronizadas, o que significa que containers criados com runc são portáveis e podem ser executados em outros ambientes compatíveis com OCI.
* **História do runc:** Originalmente, o runc era parte integrante do Docker, mas com a criação da OCI, ele foi extraído e transformado em um projeto independente para servir como um runtime universal de containers. Isso ajudou a promover um ecossistema mais aberto e interoperável, onde múltiplas ferramentas podem compartilhar o mesmo runtime.

### Funcionamento:
Se você tiver o containerd e o runc instalados, é possível criar um container diretamente sem usar o Docker. Primeiro, você deve preparar uma configuração para o container usando um arquivo JSON seguindo as especificações da OCI.

Depois, o runc pode ser usado para inicializar o container com esse arquivo de configuração. Esse processo demonstra como o runc atua como o executor direto do container, enquanto o containerd ou Docker fornecem a camada de abstração para facilitar o gerenciamento.

> **Resumo:**
> O runc é um componente crucial no ecossistema de containers, responsável pela criação dos containers em um nível baixo, utilizando as funcionalidades do kernel Linux. Ele trabalha em conjunto com o containerd, que faz a gestão do ciclo de vida dos containers, garantindo que o runc seja usado de forma eficiente e conforme os padrões definidos pela OCI.