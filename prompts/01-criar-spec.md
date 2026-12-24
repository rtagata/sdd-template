# Prompt 01 — Criar a especificação

## Para que serve

Transformar uma ideia descrita em linguagem comum em requisitos numerados, testáveis e com fora de escopo explícito.

## Quando usar

No começo de uma funcionalidade nova, antes de qualquer código.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}}, especialista em {{DOMINIO}}.
Sua responsabilidade é transformar a ideia abaixo em uma especificação verificável, sem inventar funcionalidade que não foi pedida.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Ideia: {{DESCRICAO_DA_IDEIA_EM_LINGUAGEM_COMUM}}
Leia docs/constitution.md antes de escrever.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Crie specs/{{FUNCIONALIDADE}}/spec.md com objetivo, requisitos funcionais numerados (RF-01, RF-02, ...), requisitos não funcionais e fora de escopo explícito.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Cada requisito deve ser verificável por teste ou demonstração reproduzível.
- Não crie código nesta etapa.
- Não faça commit sem autorização explícita.
- Se faltar uma decisão importante, pergunte em vez de presumir.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
- Requisitos numerados sem duplicidade e sem buraco na numeração.
- Casos de erro descritos, não só o caminho feliz.
- Fora de escopo explícito e coerente com a ideia.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Apresente o arquivo criado e liste as decisões que você presumiu e as perguntas em aberto.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET, especialista em API REST.
Sua responsabilidade é transformar a ideia abaixo em uma especificação verificável, sem inventar funcionalidade que não foi pedida.
</role>

<context>
Projeto: ApiTarefas.
Ideia: uma API REST simples para criar, listar e concluir tarefas. Título é obrigatório. Sem login, sem banco externo por enquanto.
Leia docs/constitution.md antes de escrever.
</context>

<task>
Crie specs/001-criar-tarefa/spec.md com objetivo, requisitos funcionais numerados (RF-01, RF-02, ...), requisitos não funcionais e fora de escopo explícito.
</task>

<rules>
- Cada requisito deve ser verificável por teste ou demonstração reproduzível.
- Não crie código nesta etapa.
- Não faça commit sem autorização explícita.
- Se faltar uma decisão importante, pergunte em vez de presumir.
</rules>

<acceptance>
- Requisitos numerados sem duplicidade e sem buraco na numeração.
- Casos de erro descritos, não só o caminho feliz.
- Fora de escopo explícito e coerente com a ideia.
</acceptance>

<output>
Apresente o arquivo criado e liste as decisões que você presumiu e as perguntas em aberto.
</output>

## Como conferir a resposta

- Todo requisito dá para testar, ou algum é desejo disfarçado?
- O caso de erro está descrito?
- O fora de escopo protege contra invenção?
- Ele perguntou o que faltava, em vez de presumir em silêncio?
