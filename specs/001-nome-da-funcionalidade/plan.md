# Plano de construção de {{NOME_DA_FUNCIONALIDADE}}

## Arquitetura e projetos

<!-- O QUE ESCREVER AQUI: como o sistema será construído.
     Projetos, responsabilidade de cada um e dependências permitidas.
     A tabela abaixo é o contrato de fronteiras. -->

| Projeto | Responsabilidade | Dependências permitidas |
|---|---|---|
| `{{Projeto.Domain}}` | Entidades, value objects, regras e invariantes | Nenhum projeto externo da solução |
| `{{Projeto.Application}}` | Casos de uso, políticas, contratos e orquestração | `Domain` |
| `{{Projeto.Infrastructure}}` | Persistência e integrações externas | `Application`, `Domain` e bibliotecas externas |
| `{{Projeto.Api}}` | API HTTP e ponto de composição | `Application`, `Infrastructure` |

Adicionar projetos de teste correspondentes e testes de integração dos fluxos completos. Dependências de teste apontam para o projeto sob teste e nunca introduzem dependência inversa em produção.

## Componentes e decisões

<!-- O QUE ESCREVER AQUI: banco, filas, cache, modelos, configuração
     e segredos. Uma decisão por item, com o porquê em uma frase. -->
- **{{Componente}}:** {{decisão e motivo}}.
- **Configuração e segredos:** segredos ficam fora do código e não são versionados; a documentação explica a configuração local segura sem publicar valores secretos.

## Fases de construção

<!-- O QUE ESCREVER AQUI: a ordem de construção, em fases nomeadas
     pelo que entregam. Linguagem de produto, não de curso. -->
1. **Fase 1 Especificação e fundação:** aprovar a documentação, criar solução e projetos, validar fronteiras.
2. **Fase 2 {{Nome da fase}}:** {{o que esta fase entrega}}.
3. **Fase 3 {{Nome da fase}}:** {{o que esta fase entrega}}.

Cada fase só começa após os critérios e evidências da fase anterior serem verificados. Decisões abertas que mudem comportamento ou segurança devem ser submetidas ao desenvolvedor com opções e consequências.
