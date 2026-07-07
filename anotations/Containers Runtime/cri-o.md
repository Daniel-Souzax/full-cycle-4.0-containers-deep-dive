# Container Runtimes - CRI-O

* Criado em 2016, o CRI-O foi desenvolvido para ser compatível com o Kubernetes, visando fornecer um ambiente leve e seguro para rodar containers.
* Extremamente leve, tem o foco apenas e recursos básicos para executar os containers
* Inicialização rápida e baixo consumo de recursos computacionais
* Foco em segurança, utilizando diversos recursos de isolamento. Ex: SELinux (Security-Enhanced Linux)
* Recursos para monitorar o status, desempenho e coleta de logs
* Suporte a outros Runtimes
    * Apesar de ser um Runtime, ele também atua como um orquestrador, logo, há a possibilidade do CRI-O gerenciar outro runtime sem ser o dele mesmo