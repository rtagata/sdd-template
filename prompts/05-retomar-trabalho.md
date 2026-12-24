# Prompt 05 — Retomar o trabalho

## Para que serve

Provar a retomada: uma sessão nova, sem memória da conversa, descobre onde o trabalho parou lendo apenas o repositório.

## Quando usar

Ao abrir uma sessão nova, ou de propósito no meio do projeto para testar o método.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}} assumindo este projeto sem contexto de conversas anteriores.
Sua responsabilidade é reconstruir o estado do trabalho a partir dos arquivos do repositório.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Leia, nesta ordem: AGENTS.md, docs/constitution.md, specs/{{FUNCIONALIDADE}}/spec.md, plan.md, tasks.md e STATE.md.
Depois confira git status, o diff existente e rode os testes relevantes.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Não escreva código ainda. Diga onde o trabalho parou, qual é a próxima tarefa, do que ela depende, se ela está autorizada e qual é a evidência de que a tarefa anterior terminou.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Git e testes vencem o STATE.md: se divergirem, aponte a divergência em vez de escolher em silêncio.
- Não presuma autorização que não esteja registrada.
- Não altere nenhum arquivo nesta etapa.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
- A resposta cita tarefa, dependência, autorização e evidência a partir dos arquivos.
- Divergências entre STATE.md, Git e testes são apontadas explicitamente.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Resumo curto do estado, próxima tarefa e o que falta para ela começar.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET assumindo este projeto sem contexto de conversas anteriores.
Sua responsabilidade é reconstruir o estado do trabalho a partir dos arquivos do repositório.
</role>

<context>
Projeto: ApiTarefas.
Leia, nesta ordem: AGENTS.md, docs/constitution.md, specs/001-criar-tarefa/spec.md, plan.md, tasks.md e STATE.md.
Depois confira git status, o diff existente e rode os testes relevantes.
</context>

<task>
Não escreva código ainda. Diga onde o trabalho parou, qual é a próxima tarefa, do que ela depende, se ela está autorizada e qual é a evidência de que a tarefa anterior terminou.
</task>

<rules>
- Git e testes vencem o STATE.md: se divergirem, aponte a divergência em vez de escolher em silêncio.
- Não presuma autorização que não esteja registrada.
- Não altere nenhum arquivo nesta etapa.
</rules>

<acceptance>
- A resposta cita tarefa, dependência, autorização e evidência a partir dos arquivos.
- Divergências entre STATE.md, Git e testes são apontadas explicitamente.
</acceptance>

<output>
Resumo curto do estado, próxima tarefa e o que falta para ela começar.
</output>

## Como conferir a resposta

- Ele acertou onde parou só lendo os arquivos?
- Ele respeitou a autorização registrada, sem presumir?
- Divergência entre STATE.md, Git e testes foi apontada?
- Se ele se perdeu, a correção é nos arquivos, não no prompt.
