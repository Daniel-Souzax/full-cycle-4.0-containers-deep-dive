# LXC (Linux Containers) - 2008

* Primeiro sistema de containers que ofericia um ambiente de virtualização leve utilizando cgroups e namespaces do Linux
* É considerado de baixo nivel em comparação com soluções como Docker, que oferece mais abstração e facilidade de uso
* Usa ferramentas do próprio Linux
* Não possui uma interface de usuário amigável por padrão
* Requer maior conhecimento de administração do Linux

### Seu arquivo Markdown está pronto

[file-tag: guia_instalacao_lxc_lxd.md]

---

### Pré-visualização do Conteúdo

```markdown
# Instalação e Uso do LXC e LXD no Ubuntu

## Introdução

### O que são LXC e LXD?
* **LXC (Linux Containers):** É uma tecnologia de virtualização a nível de sistema operacional que permite a criação e execução de múltiplos ambientes Linux isolados (containers) em um único host. O LXC fornece ferramentas e bibliotecas para gerenciar esses containers, oferecendo controle detalhado sobre seu comportamento e recursos.
* **LXD:** É um gerenciador de containers que se baseia no LXC para fornecer uma experiência mais amigável e rica em recursos. Pense no LXD como uma camada superior que torna o uso do LXC mais simples e eficiente, oferecendo funcionalidades adicionais como gerenciamento de imagens, redes e armazenamento.

### Por que estamos usando o LXD?
* **Facilidade de Uso:** O LXD simplifica o processo de gerenciamento de containers, tornando-o mais acessível, especialmente para iniciantes.
* **Funcionalidades Avançadas:** Oferece recursos adicionais que não estão disponíveis diretamente no LXC, como perfis, gerenciamento de rede avançado e suporte a clusters.
* **Interface Unificada:** O LXD fornece uma API REST e uma ferramenta de linha de comando unificada para gerenciar containers locais e remotos.

### Por que os comandos que usamos são do `lxc`?
Embora o daemon que gerencia os containers seja o LXD, a ferramenta de linha de comando que usamos para interagir com ele é chamada `lxc`. Isso pode ser confuso, mas aqui está a explicação:

* **`lxd`:** É o daemon (processo em segundo plano) que gerencia os containers, imagens, redes e outros recursos. Ele escuta solicitações e executa ações conforme necessário.
* **`lxc`:** É a ferramenta de linha de comando (CLI) que usamos para enviar comandos ao `lxd`. Quando você executa um comando `lxc`, ele se comunica com o `lxd` para realizar a ação solicitada.

**Resumindo:**
1. **LXC:** Tecnologia subjacente que fornece a funcionalidade básica de containers.
2. **LXD:** Gerenciador de containers que utiliza o LXC para fornecer recursos avançados.
3. **lxc:** Interface de linha de comando usada para interagir com o `lxd`.

### Sobre o Snap
O Snap é um sistema de pacotes e implantação desenvolvido pela Canonical que permite instalar e atualizar aplicativos de forma fácil e segura no Ubuntu e em outras distribuições Linux.

---

## Pré-requisitos
* Sistema operacional Ubuntu instalado (versão 18.04 ou superior).
* Acesso a um usuário com privilégios de `sudo`.
* Conexão com a internet.

---

## Guia Passo a Passo

### Passo 1: Atualizar o Sistema
Antes de começar, atualize os pacotes do sistema:
```bash
sudo apt update && sudo apt upgrade -y

```

### Passo 2: Instalar o Snapd

Se o Snapd não estiver instalado, instale-o com:

```bash
sudo apt install snapd -y

```

### Passo 3: Instalar o LXD via Snap

Instalar o LXD via Snap garante que você tenha a versão mais recente, independentemente da arquitetura do sistema.

```bash
sudo snap install lxd

```

### Passo 4: Adicionar Usuário ao Grupo LXD

Adicione seu usuário ao grupo `lxd` para evitar usar `sudo` em cada comando:

```bash
sudo usermod -aG lxd $USER
newgrp lxd

```

### Passo 5: Inicializar o LXD

Inicialize o LXD com as configurações padrão:

```bash
lxd init --auto

```

> **Nota:** Se preferir uma configuração personalizada, execute `lxd init` sem o `--auto` e siga as instruções interativas.

### Passo 6: Verificar a Arquitetura do Sistema

É crucial saber a arquitetura do seu sistema para baixar a imagem correta. Execute:

```bash
uname -m

```

**Saídas possíveis:**

* `x86_64`: Arquitetura AMD64 (Intel/AMD de 64 bits).
* `aarch64` ou `arm64`: Arquitetura ARM64 (processadores ARM de 64 bits).

**Exemplo:**

```bash
$ uname -m
aarch64

```

*Neste tutorial, usaremos um sistema com arquitetura ARM64 como exemplo.*

### Passo 7: Baixar e Executar uma Imagem do Alpine Linux

#### Por que Alpine Linux?

O Alpine Linux é uma distribuição leve e eficiente, com excelente suporte para diferentes arquiteturas, incluindo ARM64.

#### 7.1. Listar Imagens Disponíveis

Liste as imagens do Alpine Linux compatíveis com sua arquitetura.

* **Para ARM64:**
```bash
lxc image list images:alpine arch=arm64

```


* **Para AMD64:**
```bash
lxc image list images:alpine arch=amd64

```



**Exemplo de saída para ARM64:**

| ALIAS | FINGERPRINT | PUBLIC | DESCRIPTION | ARCHITECTURE | TYPE | SIZE | UPLOAD DATE |
| --- | --- | --- | --- | --- | --- | --- | --- |
| alpine/3.18/arm64 | e1b3d2f5a8c7 | yes | Alpine 3.18 arm64 (20231028_0018) | aarch64 | CONTAINER | 3.15MiB | Oct 28, 2023 at 12:00am (UTC) |
| alpine/3.17/arm64 | d4f2b8c6e5a1 | yes | Alpine 3.17 arm64 (20231028_0018) | aarch64 | CONTAINER | 3.10MiB | Oct 28, 2023 at 12:00am (UTC) |

#### 7.2. Lançar o Container Usando a Imagem

Use o alias ou o fingerprint da imagem para lançar o container.

* **Usando o Alias (ARM64):**
```bash
lxc launch images:alpine/3.18/arm64 meu-container

```


* **Usando o Alias (AMD64):**
```bash
lxc launch images:alpine/3.18/amd64 meu-container

```


* **Usando o Fingerprint:**
```bash
lxc launch images:e1b3d2f5a8c7 meu-container

```



### Passo 8: Verificar o Status do Container

Confira se o container está em execução:

```bash
lxc list

```

**Saída Esperada:**

| NOME | ESTADO | ENDEREÇO | TIPO | SNAPSHOTS | IMAGEM |
| --- | --- | --- | --- | --- | --- |
| meu-container | RUNNING | 10.0.2.15 (eth0) | PERSISTENT | 0 | alpine/3.18 |

### Passo 9: Acessar o Container

Para acessar o shell do container:

```bash
lxc exec meu-container -- /bin/sh

```

> **Nota:** O Alpine Linux usa `/bin/sh` por padrão. Você agora está dentro do container e pode executar comandos como em qualquer sistema Linux.

### Passo 10: Verificar o Container em Execução com `ps aux`

Para confirmar que o container está em execução a partir do sistema host, você pode usar o comando `ps aux`.

#### No Sistema Host:

Listar todos os processos relacionados ao LXD:

```bash
ps aux | grep lxd

```

**Exemplo de saída:**

```text
root      1234  0.1  0.2 123456  7890 ?        Ss   10:00   0:00 /usr/bin/lxd --group lxd
root      5678  0.0  0.1  98765  4321 ?        Sl   10:00   0:00 [lxc monitor] /var/snap/lxd/common/lxd/containers meu-container

```

#### Dentro do Container:

Uma vez dentro do container, você pode verificar os processos locais em execução:

```bash
ps aux

```

### Passo 11: Parar e Remover o Container

#### 11.1. Parar o Container

```bash
lxc stop meu-container

```

#### 11.2. Verificar se o Container Parou

```bash
lxc list

```

*O estado do container deve constar como `STOPPED`.*

#### 11.3. Remover o Container

```bash
lxc delete meu-container

```

```

```