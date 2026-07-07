# containerd vs runc

* **containerd**
    * É um daemon que atua como runtime de alto nível
    * Gerencia o ciclo de vida dos containers (download de imagens, armazenamento, rede e monitoramento)
    * Quando um container é iniciado, o containerd monitora para garantir a execução

* **runc**
    * É um runtime de baixo nível que lida diretamente com a criação e execução dos processos nos containers. Foco é na inicialização e execução.

* **Integração**
    * O containerd utiliza o runc como seu runtime para a execução dos containers.
    * Quando um container é iniciado, o containerd delega ao runc a tarefa de criação e execução
    * Após o container estar em execução, o containerd assume a responsabilidade de fazer o monitoramento de seu estado