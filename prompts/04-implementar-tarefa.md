# Prompt 04 — Implementar uma tarefa

## Para que serve

Mandar o agente implementar uma única tarefa do tasks.md, com testes e evidência, sem avançar para a próxima.

## Quando usar

Depois que spec, plano e tarefas foram aprovados e a tarefa foi autorizada por você.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}}, especialista em {{DOMINIO}}.
Sua responsabilidade é implementar uma única tarefa por vez, sem inventar requisito fora da especificação.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Leia, nesta ordem: AGENTS.md, docs/constitution.md, specs/{{FUNCIONALIDADE}}/spec.md, plan.md, tasks.md e STATE.md.
Confira git status e o diff existente antes de codar.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Implemente a tarefa {{TAREFA_ID}} descrita em tasks.md.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Não implemente a próxima tarefa.
- Não faça commit sem autorização explícita.
- Não altere a spec sem registrar a mudança nela primeiro.
- Preserve alterações preexistentes e não relacionadas.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
{{CRITERIO_DE_ACEITE_DA_TAREFA}}
- Testes automatizados do critério passam.
- Build sem erros.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Liste arquivos criados/alterados, saída dos testes, status atualizado da tarefa e STATE.md sincronizado. Pare e aguarde autorização para commitar.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET, especialista em API REST.
Sua responsabilidade é implementar uma única tarefa por vez, sem inventar requisito fora da especificação.
</role>

<context>
Projeto: ApiTarefas.
Leia, nesta ordem: AGENTS.md, docs/constitution.md, specs/001-criar-tarefa/spec.md, plan.md, tasks.md e STATE.md.
Confira git status e o diff existente antes de codar.
</context>

<task>
Implemente a tarefa T-02: criar tarefa com título obrigatório.
</task>

<rules>
- Não implemente a T-03.
- Não faça commit sem autorização explícita.
- Não altere a spec sem registrar a mudança nela primeiro.
- Preserve alterações preexistentes e não relacionadas.
</rules>

<acceptance>
- POST /tarefas com título válido retorna 201.
- POST /tarefas sem título retorna 400 com o motivo.
- Testes automatizados dos dois casos passam.
- Build sem erros.
</acceptance>

<output>
Liste arquivos criados/alterados, saída dos testes, status atualizado da T-02 e STATE.md sincronizado. Pare e aguarde autorização para commitar.
</output>

## Como conferir a resposta

- Ele implementou só a tarefa pedida?
- Os testes do critério de aceite passaram, com saída mostrada?
- Status da tarefa e STATE.md foram atualizados com a evidência?
- Ele parou e esperou autorização para commitar?
