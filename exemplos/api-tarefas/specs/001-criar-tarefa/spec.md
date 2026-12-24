# Especificação de Criar tarefa

## Objetivo e convenções

O ApiTarefas é uma API REST local de tarefas, implementada em C#/.NET 10. Ele permite criar, listar e concluir tarefas, e só aceita tarefa com título válido.

Os termos **deve** e **não deve** são normativos. Os requisitos abaixo são verificáveis por testes automatizados.

## Requisitos funcionais

### Criação

- **RF-01 — Criar tarefa:** o sistema deve aceitar `POST /tarefas` com título válido e retornar `201` com o identificador gerado, o título e o estado inicial pendente.
- **RF-02 — Título obrigatório:** o sistema deve recusar título ausente, vazio ou só com espaços, retornando `400` com o motivo da recusa, sem persistir nada.
- **RF-03 — Identificador único:** cada tarefa criada deve receber um identificador único, nunca reutilizado.

### Consulta e conclusão

- **RF-04 — Listar tarefas:** o sistema deve retornar as tarefas criadas em `GET /tarefas`, com identificador, título e estado.
- **RF-05 — Concluir tarefa:** o sistema deve marcar uma tarefa existente como concluída em `POST /tarefas/{id}/concluir` e retornar `404` para identificador inexistente.

## Requisitos não funcionais

- **RNF-01:** execução e armazenamento devem funcionar localmente, sem serviços pagos ou dependência de nuvem.
- **RNF-02:** falhas de validação devem ser explícitas e nunca convertidas em sucesso silencioso.

## Fora de escopo explícito

- Login, usuários e permissões.
- Banco de dados externo, filas e notificações.
- Edição e exclusão de tarefas.
