# Prompt 06 — Revisar a entrega

## Para que serve

Conferir o trabalho entregue contra spec, constitution e testes, listando divergências sem corrigir nada ainda.

## Quando usar

Depois que uma tarefa ou fase foi implementada e antes de aprovar ou commitar.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}} atuando como revisor.
Sua responsabilidade é encontrar divergências entre o que foi entregue e o que foi especificado, sem corrigir nada nesta etapa.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Leia docs/constitution.md, specs/{{FUNCIONALIDADE}}/spec.md, plan.md, tasks.md e STATE.md.
Examine o diff atual e rode os testes.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Revise a entrega da tarefa {{TAREFA_ID}} contra o critério de aceite, os requisitos da spec e as leis da constitution.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Não corrija nada nesta etapa; apenas liste.
- Cada divergência precisa de evidência: arquivo, linha ou saída de teste.
- Separe divergência real de preferência de estilo.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
- Lista de divergências com evidência, ou declaração explícita de que nenhuma foi encontrada.
- Resultado dos testes registrado.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Divergências em ordem de gravidade, cada uma com evidência e correção sugerida.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET atuando como revisor.
Sua responsabilidade é encontrar divergências entre o que foi entregue e o que foi especificado, sem corrigir nada nesta etapa.
</role>

<context>
Projeto: ApiTarefas.
Leia docs/constitution.md, specs/001-criar-tarefa/spec.md, plan.md, tasks.md e STATE.md.
Examine o diff atual e rode os testes.
</context>

<task>
Revise a entrega da tarefa T-02 contra o critério de aceite, os requisitos da spec e as leis da constitution.
</task>

<rules>
- Não corrija nada nesta etapa; apenas liste.
- Cada divergência precisa de evidência: arquivo, linha ou saída de teste.
- Separe divergência real de preferência de estilo.
</rules>

<acceptance>
- Lista de divergências com evidência, ou declaração explícita de que nenhuma foi encontrada.
- Resultado dos testes registrado.
</acceptance>

<output>
Divergências em ordem de gravidade, cada uma com evidência e correção sugerida.
</output>

## Como conferir a resposta

- Cada divergência tem evidência, ou é opinião?
- Ele corrigiu algo sem autorização? Não podia.
- Os testes foram rodados de verdade?
- Divergência real foi separada de gosto pessoal?
