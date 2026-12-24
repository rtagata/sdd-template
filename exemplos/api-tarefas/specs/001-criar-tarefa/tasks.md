# Tarefas de construção

Concluir uma tarefa por vez e não iniciar a seguinte sem a evidência da atual. Dependências referem-se aos IDs abaixo; `—` significa sem dependência.

| ID | Fase | Tarefa | Dependência | Critério de aceite | Evidência exigida | Status | Evidência obtida |
|---|---:|---|---|---|---|---|---|
| T-01 | 1 | Criar solução e projetos com fronteiras de arquitetura | — | Projetos de produção e de teste compilam; nenhuma referência aponta para fora das regras de dependência | Saída de build e teste de dependências | Concluída | Build com 0 erros; teste de arquitetura aprovado |
| T-02 | 2 | Criar tarefa com título obrigatório | T-01 | `POST /tarefas` com título válido retorna `201`; sem título retorna `400` com o motivo e não persiste nada | Testes automatizados dos dois casos | Concluída | 4 testes aprovados, incluindo título ausente, vazio e só com espaços |
| T-03 | 3 | Listar e concluir tarefas | T-02 | `GET /tarefas` lista as tarefas; concluir existente retorna sucesso e identificador inexistente retorna `404` | Testes automatizados de listagem, conclusão e `404` | Pendente | — |
