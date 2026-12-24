# Prompt 02 — Criar o plano de construção

## Para que serve

Definir arquitetura, projetos, dependências permitidas e fases a partir da especificação aprovada.

## Quando usar

Depois que você leu e aprovou a spec. Nunca antes.

## Modelo para copiar

<!-- O QUE ESCREVER AQUI: nível, especialidade e responsabilidade do agente. Não é elogio, é limite de atuação. -->
<role>
Você é um desenvolvedor sênior {{STACK}}, especialista em {{DOMINIO}}.
Sua responsabilidade é propor como construir o que a especificação aprovada pede, sem mudar o que ela pede.
</role>

<!-- O QUE ESCREVER AQUI: fatos do projeto e onde estão. Sem fato aqui, o agente inventa. -->
<context>
Projeto: {{NOME_DO_PROJETO}}.
Leia docs/constitution.md e specs/{{FUNCIONALIDADE}}/spec.md.
</context>

<!-- O QUE ESCREVER AQUI: uma ordem só, com verbo e objeto. Duas tarefas no mesmo prompt viram bagunça. -->
<task>
Crie specs/{{FUNCIONALIDADE}}/plan.md com arquitetura, projetos e responsabilidades, tabela de dependências permitidas, componentes e decisões, e fases de construção em ordem.
</task>

<!-- O QUE ESCREVER AQUI: proibições e fronteiras. O que não pode fazer importa tanto quanto o que pode. -->
<rules>
- Não altere requisitos da spec. Se algo nela for inviável, pare e apresente o problema com opções.
- Dependências de código apontam para dentro, conforme a constitution.
- Não crie código nem commit nesta etapa.
</rules>

<!-- O QUE ESCREVER AQUI: como provar que terminou. Sem critério, "pronto" é opinião. -->
<acceptance>
- Cada projeto tem responsabilidade única e dependências explícitas.
- Toda decisão de componente tem motivo em uma frase.
- As fases entregam valor em ordem e respeitam as dependências.
</acceptance>

<!-- O QUE ESCREVER AQUI: formato da entrega. É o que você confere quando o agente terminar. -->
<output>
Apresente o plano e liste as decisões que precisam da minha aprovação.
</output>

## Exemplo preenchido

<role>
Você é um desenvolvedor sênior .NET, especialista em API REST.
Sua responsabilidade é propor como construir o que a especificação aprovada pede, sem mudar o que ela pede.
</role>

<context>
Projeto: ApiTarefas.
Leia docs/constitution.md e specs/001-criar-tarefa/spec.md.
</context>

<task>
Crie specs/001-criar-tarefa/plan.md com arquitetura, projetos e responsabilidades, tabela de dependências permitidas, componentes e decisões, e fases de construção em ordem.
</task>

<rules>
- Não altere requisitos da spec. Se algo nela for inviável, pare e apresente o problema com opções.
- Dependências de código apontam para dentro, conforme a constitution.
- Não crie código nem commit nesta etapa.
</rules>

<acceptance>
- Cada projeto tem responsabilidade única e dependências explícitas.
- Toda decisão de componente tem motivo em uma frase.
- As fases entregam valor em ordem e respeitam as dependências.
</acceptance>

<output>
Apresente o plano e liste as decisões que precisam da minha aprovação.
</output>

## Como conferir a resposta

- Algum projeto ficou com responsabilidade demais?
- A tabela de dependências respeita a constitution?
- As fases estão em ordem executável?
- Ele mudou algum requisito disfarçado de plano?
