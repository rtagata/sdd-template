# SDD Template

Modelo reutilizável de **Spec-Driven Development (SDD)** para construir software com um agente de IA sem perder o fio do trabalho entre sessões.

A ideia é simples: a especificação vem antes do código, cada tarefa tem critério de aceite e evidência, e o estado do projeto fica registrado no repositório. Uma sessão nova, sem memória da conversa anterior, lê os arquivos, descobre onde o trabalho parou e continua sem refazer o que já foi feito.

## Estrutura

| Caminho | Para que serve |
|---|---|
| `AGENTS.md` | Manual que o agente lê primeiro: ritual de retomada, regras de execução e limites de autorização. |
| `STATE.md` | Placa de onde o trabalho parou: situação atual, próxima tarefa, autorização e evidências. |
| `docs/constitution.md` | Leis invioláveis do projeto: regras curtas, claras e verificáveis. |
| `specs/001-nome-da-funcionalidade/spec.md` | O que será construído: requisitos numerados, testáveis e fora de escopo explícito. |
| `specs/001-nome-da-funcionalidade/plan.md` | Como será construído: arquitetura, projetos, dependências permitidas e fases. |
| `specs/001-nome-da-funcionalidade/tasks.md` | Tarefas pequenas, com dependência, critério de aceite, evidência exigida, status e evidência obtida. |
| `prompts/` | Comandos reutilizáveis para o agente, anotados bloco a bloco, com exemplo preenchido e lista de conferência. |
| `exemplos/api-tarefas/` | Um caso pequeno e completo, com os mesmos arquivos já preenchidos e o resultado esperado. |

## Fluxo de uso

1. Copie este modelo para o repositório do novo projeto.
2. Renomeie `specs/001-nome-da-funcionalidade/` para o nome real da funcionalidade.
3. Preencha os espaços `{{...}}` e remova os comentários de orientação `<!-- ... -->` dos arquivos do projeto.
4. Use os prompts na ordem:
   - `prompts/01-criar-spec.md`: transformar a ideia em requisitos testáveis.
   - `prompts/02-criar-plano.md`: definir arquitetura, projetos e fases a partir da spec aprovada.
   - `prompts/03-criar-tarefas.md`: quebrar o plano em tarefas pequenas e verificáveis.
   - `prompts/04-implementar-tarefa.md`: implementar uma única tarefa, com testes e evidência.
   - `prompts/05-retomar-trabalho.md`: sessão nova descobre onde parou lendo apenas o repositório.
   - `prompts/06-revisar-entrega.md`: conferir a entrega contra spec, constitution e testes.
   - `prompts/07-fechar-e-commitar.md`: atualizar o estado, commitar e publicar, somente com autorização explícita.
5. Aprove cada etapa antes de avançar. Uma tarefa por vez.

## Princípios

- Especificação antes do código.
- Uma tarefa por vez, com dependência e critério de aceite claros.
- Tarefa concluída exige evidência verificável: teste executado, saída observável ou arquivo conferido.
- Nada é criado, publicado ou commitado sem autorização explícita do desenvolvedor.
- Instruções temporárias de trabalho não entram no README do projeto; instruções para agentes ficam em `AGENTS.md` e o histórico fica no Git.
- O estado registrado no repositório vale mais do que a memória da conversa.

## Exemplo

A pasta [`exemplos/api-tarefas/`](exemplos/api-tarefas/README.md) mostra o modelo preenchido para uma API REST de tarefas: constitution, spec, plano, tarefas, estado, um prompt preenchido e o resultado esperado de uma entrega aprovada.
