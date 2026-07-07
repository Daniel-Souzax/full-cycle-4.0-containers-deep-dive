# Container Runtimes - Podman

* Criado em 2018
* Não precisa de daemon (daemonless)
* Cada container criado realmente se torna um processo independente do SO
* Compatível com imagens e Dockerfiles
* Suporta rootless containers (containers executados sem permissões de root)
* Focado em segurança e compatibilidade com Kubernetes e também possui o conceito de Pods
* Possui um projeto Podman Desktop, tentando ser similar ao Docker Desktop (produto da Docker Inc.)
* Trabalha de forma muito leve sem o overhead de um daemon
* Não há benchmarks exatos provando que Podman é mais rápido que Docker ou não. Tudo depende do contexto, inclusive, a quantidade de containers a ser executada.