# Plano de construção de Criar tarefa

## Arquitetura e projetos

| Projeto | Responsabilidade | Dependências permitidas |
|---|---|---|
| `ApiTarefas.Domain` | Entidade Tarefa e regras de validação | Nenhum projeto externo da solução |
| `ApiTarefas.Application` | Casos de uso de criar, listar e concluir | `Domain` |
| `ApiTarefas.Infrastructure` | Repositório em memória | `Application`, `Domain` |
| `ApiTarefas.Api` | Endpoints HTTP e ponto de composição | `Application`, `Infrastructure` |

Projetos de teste correspondentes, com testes de integração dos endpoints.

## Componentes e decisões

- **Persistência:** repositório em memória nesta etapa, atrás de uma interface da Application, para trocar depois sem tocar nos casos de uso.
- **Configuração e segredos:** nenhum segredo nesta etapa; configuração local fora do código quando existir.

## Fases de construção

1. **Fase 1 Especificação e fundação:** documentação aprovada, solução e projetos criados, fronteiras validadas.
2. **Fase 2 Criação de tarefas:** endpoint de criação com validação de título e testes.
3. **Fase 3 Consulta e conclusão:** listagem, conclusão e fechamento da documentação.

Cada fase só começa após os critérios e evidências da fase anterior serem verificados.
