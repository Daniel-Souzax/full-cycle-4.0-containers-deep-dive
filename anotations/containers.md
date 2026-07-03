# O que são Containers?

Um container é uma unidade padronizada de software que empacota o código e todas as suas dependências para que o software seja executado de forma rápida e consistente em qualquer ambiente.

## Principais Características

* **Imutabilidade:** O container não muda depois de criado; novas versões geram novos containers.
* **Isolamento:** Isolamento de processos e recursos computacionais do sistema hospedeiro.
* **Leveza:** É executado diretamente como um processo no sistema operacional, sem o peso de uma máquina virtual.
* **Utilização do Kernel do SO:** Não possui a necessidade de instalar um novo Sistema Operacional.
  * O container é "enganado" pensando que tem um SO próprio.
  * A visibilidade é limitada apenas aos processos gerados por ele mesmo.
* **Agilidade:** Muito rápido para iniciar, ser removido ou parado, pois não há necessidade de dar "boot".
* **Baseado em Imagens:** Utiliza imagens imutáveis para ser executado (conceito similar a um *snapshot*).
* **Compatibilidade:** Roda nativamente no Linux. Para rodar no Windows, necessita do WSL (ambiente que roda Linux por baixo dos panos).
* **Padronização:** Acabou de vez com a clássica desculpa: *"Na minha máquina funciona"*.