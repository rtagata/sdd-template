# Resultado esperado da T-02

Este arquivo mostra a cara de uma entrega aprovada da tarefa T-02, para comparar com o que o agente entregar.

## Arquivos que nasceram ou mudaram

- `src/ApiTarefas.Domain/Tarefa.cs`: entidade e validação de título.
- `src/ApiTarefas.Application/CriarTarefa.cs`: caso de uso de criação.
- `src/ApiTarefas.Api/Program.cs`: endpoint `POST /tarefas`.
- `tests/ApiTarefas.Tests/CriarTarefaTests.cs`: testes dos casos válido e inválido.
- `specs/001-criar-tarefa/tasks.md`: T-02 como Concluída, com evidência obtida.
- `STATE.md`: situação atual, evidência e próxima tarefa aguardando autorização.

## Evidência apresentada

```text
Build: 0 erros, 0 avisos.
Testes: 4 aprovados, 0 reprovados.
- Criar com título válido retorna 201.
- Criar sem título retorna 400 com o motivo.
- Criar com título vazio retorna 400.
- Criar com título só com espaços retorna 400.
```

## O que uma entrega reprovada parece

- Implementou a T-02 e já emendou a listagem da T-03 sem autorização.
- Disse que os testes passaram, mas não mostrou a saída.
- Marcou a tarefa como concluída sem registrar evidência em `tasks.md` e `STATE.md`.
- Fez commit antes da aprovação do desenvolvedor.
