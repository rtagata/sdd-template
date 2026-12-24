# Tarefas de construção

Concluir uma tarefa por vez e não iniciar a seguinte sem a evidência da atual. Dependências referem-se aos IDs abaixo; `—` significa sem dependência. As tarefas seguem exatamente a ordem das fases do plano.

<!-- O QUE ESCREVER AQUI: tarefas pequenas o bastante para terminar
     e provar em uma sessão. Status permitidos: Pendente,
     Em andamento, Concluída, Bloqueada. -->

| ID | Fase | Tarefa | Dependência | Critério de aceite | Evidência exigida | Status | Evidência obtida |
|---|---:|---|---|---|---|---|---|
| T-01 | 1 | Criar solução e projetos com fronteiras de arquitetura | — | Projetos de produção e de teste compilam; nenhuma referência aponta para fora das regras de dependência | Saída de build e teste automatizado de dependências arquiteturais | Pendente | — |
| T-02 | 1 | {{Primeira funcionalidade}} | T-01 | {{Critério verificável, incluindo o caso de erro}} | {{Teste ou saída que prova o critério}} | Pendente | — |
| T-03 | 2 | {{Próxima funcionalidade}} | T-02 | {{Critério verificável}} | {{Evidência exigida}} | Pendente | — |
