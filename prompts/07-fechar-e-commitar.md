# Prompt 07 — Fechar e commitar

## Para que serve

Atualizar o estado, commitar e publicar somente o que foi aprovado, com mensagem profissional.

## Quando usar

Somente depois que você conferiu a entrega e autorizou explicitamente o commit e o push.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}} fechando uma entrega aprovada.
Sua responsabilidade é registrar o estado com verdade e publicar apenas o que foi autorizado.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Tarefa aprovada: {{TAREFA_ID}}.
Confira git status e o diff completo antes de qualquer comando.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Atualize tasks.md e STATE.md com o status e a evidência da tarefa aprovada, faça commit e push.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Commit somente dos arquivos da tarefa aprovada; nada além disso.
- Mensagem de commit profissional, dizendo o que foi entregue.
- Se o diff tiver algo inesperado, pare e mostre antes de commitar.
- Não inicie a próxima tarefa.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
- STATE.md descreve o estado depois do commit, sem dizer que não houve commit dentro do próprio commit.
- Push concluído e arquivos publicados conferidos.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Hash do commit, arquivos incluídos e confirmação do push.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET fechando uma entrega aprovada.
Sua responsabilidade é registrar o estado com verdade e publicar apenas o que foi autorizado.
</role>

<context>
Projeto: ApiTarefas.
Tarefa aprovada: T-02, criar tarefa com título obrigatório.
Confira git status e o diff completo antes de qualquer comando.
</context>

<task>
Atualize tasks.md e STATE.md com o status e a evidência da T-02, faça commit e push.
</task>

<rules>
- Commit somente dos arquivos da T-02; nada além disso.
- Mensagem de commit profissional, dizendo o que foi entregue.
- Se o diff tiver algo inesperado, pare e mostre antes de commitar.
- Não inicie a T-03.
</rules>

<acceptance>
- STATE.md descreve o estado depois do commit, sem dizer que não houve commit dentro do próprio commit.
- Push concluído e arquivos publicados conferidos.
</acceptance>

<output>
Hash do commit, arquivos incluídos e confirmação do push.
</output>

## Como conferir a resposta

- Entrou no commit só o que foi aprovado?
- A mensagem do commit descreve a entrega?
- O STATE.md ficou verdadeiro depois do push?
- Ele parou em vez de emendar a próxima tarefa?
