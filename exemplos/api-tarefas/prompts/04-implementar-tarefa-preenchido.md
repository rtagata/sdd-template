# Prompt 04 preenchido — Implementar a T-02

Este é o prompt `prompts/04-implementar-tarefa.md` já preenchido para este exemplo, do jeito que ele seria colado no agente.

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
