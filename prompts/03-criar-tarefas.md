# Prompt 03 — Criar as tarefas

## Para que serve

Quebrar o plano aprovado em tarefas pequenas, com dependência, critério de aceite e evidência exigida.

## Quando usar

Depois que você aprovou spec e plano.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}}, especialista em {{DOMINIO}}.
Sua responsabilidade é quebrar o plano aprovado em tarefas executáveis e verificáveis, uma por vez.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Leia docs/constitution.md, specs/{{FUNCIONALIDADE}}/spec.md e specs/{{FUNCIONALIDADE}}/plan.md.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Crie specs/{{FUNCIONALIDADE}}/tasks.md com a tabela de tarefas: ID, fase, tarefa, dependência, critério de aceite, evidência exigida, status e evidência obtida. Todas começam como Pendente.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Cada tarefa deve terminar e ser provada em uma sessão de trabalho.
- Nenhuma tarefa começa antes da dependência dela.
- Critério de aceite verificável, incluindo caso de erro quando houver.
- Não crie código nem commit nesta etapa.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
- IDs únicos, dependências existentes e sem ciclo.
- Toda tarefa tem critério e evidência exigida.
- A ordem das tarefas segue as fases do plano.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Apresente a tabela e aponte a tarefa que você considera maior risco e por quê.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET, especialista em API REST.
Sua responsabilidade é quebrar o plano aprovado em tarefas executáveis e verificáveis, uma por vez.
</role>

<context>
Projeto: ApiTarefas.
Leia docs/constitution.md, specs/001-criar-tarefa/spec.md e specs/001-criar-tarefa/plan.md.
</context>

<task>
Crie specs/001-criar-tarefa/tasks.md com a tabela de tarefas: ID, fase, tarefa, dependência, critério de aceite, evidência exigida, status e evidência obtida. Todas começam como Pendente.
</task>

<rules>
- Cada tarefa deve terminar e ser provada em uma sessão de trabalho.
- Nenhuma tarefa começa antes da dependência dela.
- Critério de aceite verificável, incluindo caso de erro quando houver.
- Não crie código nem commit nesta etapa.
</rules>

<acceptance>
- IDs únicos, dependências existentes e sem ciclo.
- Toda tarefa tem critério e evidência exigida.
- A ordem das tarefas segue as fases do plano.
</acceptance>

<output>
Apresente a tabela e aponte a tarefa que você considera maior risco e por quê.
</output>

## Como conferir a resposta

- Alguma tarefa está grande demais para uma sessão?
- As dependências fazem sentido, sem ciclo?
- Todo critério dá para provar com teste ou saída?
- A primeira tarefa é fundação, não funcionalidade?
