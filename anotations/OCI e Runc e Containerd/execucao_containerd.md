# Tutorial de execução do containerd

## Gerenciando Containers com containerd

O containerd é um runtime mais completo que pode ser usado para gerenciar containers de forma mais automatizada. Vamos ver como usar alguns comandos básicos do containerd para gerenciar containers.

### Passo 1: Iniciando o containerd

Primeiro, inicie o containerd como um serviço:

```bash
# Inicie o serviço containerd
sudo systemctl start containerd

```

### Passo 2: Listando Containers em Execução

Para listar os containers em execução com o containerd, use o comando:

```bash
# Liste os containers em execução
sudo ctr tasks list

```

Este comando exibirá uma lista dos containers ativos e suas informações.

### Passo 3: Baixando Imagem do Alpine

Agora, vamos usar o `ctr` para baixar a imagem do Alpine:

```bash
# Baixe a imagem do Alpine usando o containerd
sudo ctr image pull docker.io/library/alpine:latest

```

### Passo 4: Criando e Executando um Container

Com a imagem do Alpine baixada, crie e execute o container:

```bash
# Crie e execute o container
sudo ctr run --rm -t docker.io/library/alpine:latest meucontainer /bin/sh

```

Este comando cria e executa um container usando a imagem do Alpine, abrindo um shell interativo.

### Passo 5: Listando Novamente os Containers em Execução

Para verificar os containers em execução:

```bash
# Liste os containers em execução
sudo ctr tasks list

```

### Passo 6: Removendo container em execução

Para parar um container em execução, utilize o comando `ctr task kill`:

```

```