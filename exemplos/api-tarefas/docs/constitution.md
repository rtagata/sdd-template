# Constituição do ApiTarefas

Estas leis são invioláveis. Requisitos, implementação, testes e operação devem obedecê-las.

1. **Tarefa sem título não existe.** Nenhuma tarefa pode ser criada ou persistida sem título válido; a recusa deve informar o motivo.
2. **Conclusão exige evidência.** Uma tarefa só é marcada como concluída com teste executado e saída registrada em `tasks.md` e `STATE.md`.
3. **Segredos ficam protegidos.** Segredos nunca são versionados, registrados em logs ou enviados a serviços externos.
4. **Dependências apontam para dentro.** O domínio não depende de camadas externas; a API é ponto de entrada e não é referenciada por dentro.
5. **Nada sem autorização.** Nenhum commit, publicação ou nova tarefa começa sem autorização explícita do desenvolvedor.
