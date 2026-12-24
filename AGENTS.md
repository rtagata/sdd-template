# Manual de trabalho do {{NOME_DO_PROJETO}}

Leia este arquivo antes de iniciar qualquer sessão de trabalho neste repositório.

## Retomada de trabalho

Antes de escrever código, leia nesta ordem:

1. `docs/constitution.md`
2. `specs/{{FUNCIONALIDADE}}/spec.md`
3. `specs/{{FUNCIONALIDADE}}/plan.md`
4. `specs/{{FUNCIONALIDADE}}/tasks.md`
5. `STATE.md`

Depois confira `git status` e o diff existente, rode os testes relevantes e só então continue pela próxima tarefa autorizada registrada no `STATE.md`. Ao concluir, atualize o status da tarefa e o `STATE.md` com a evidência obtida.

## Regras de execução

- Trabalhe em uma tarefa por vez. Termine, valide e registre a evidência da tarefa atual antes de começar outra.
- Não marque uma tarefa como concluída sem evidência verificável: teste executado, saída observável, arquivo ou requisito conferido.
- Se houver uma decisão aberta com mais de uma opção razoável, pare e pergunte ao desenvolvedor. Apresente as opções e as consequências relevantes; não escolha silenciosamente.
- Não crie, altere em serviço externo, publique, implante nem faça commit de qualquer coisa sem autorização explícita do desenvolvedor para aquela ação.
- Preserve alterações preexistentes e não relacionadas. Não apague nem reverta trabalho alheio.
- Não implemente código enquanto a especificação não tiver sido aprovada pelo desenvolvedor.

## Padrão obrigatório para código

<!-- Ajuste esta seção para o padrão real do projeto. Exemplo para C#/.NET: -->
- Antes de cada declaração de classe, inclua documentação XML descritiva: propósito, responsabilidade, limites e invariantes importantes.
- Imediatamente acima de cada método, inclua ao menos uma linha de documentação XML `<summary>` que descreva o comportamento e o resultado.
- Aplique o padrão a classes de produção e de teste. Não use comentários para repetir literalmente o nome do símbolo.
- Respeite as fronteiras de arquitetura e as leis de `docs/constitution.md`.

## Documentação e comunicação

- Mantenha o `README.md` atualizado junto com cada etapa do projeto: propósito, arquitetura, configuração local, operação, testes e limitações.
- Registre no README apenas comandos do produto para instalação, configuração, execução e teste, cada um com seu propósito e resultado validado.
- Não registre no README instruções temporárias de trabalho, comandos dados a agentes ou histórico de correções. Instruções para agentes ficam neste arquivo; o histórico de correções fica no Git.
- Mantenha `STATE.md` sincronizado com o trabalho efetivamente concluído, a próxima tarefa autorizada e as evidências disponíveis.
- Explique bloqueios e falhas diretamente. Não use sucesso presumido, fallback silencioso nem evidência indireta para declarar conclusão.
