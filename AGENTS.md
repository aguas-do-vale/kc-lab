# kc-lab

Este é o laboratório de Keycloak da Águas do Vale. Consulte o `README.md` da
branch atual antes de alterar o ambiente. Use dados fictícios nos exemplos e
mantenha credenciais, arquivos `.env` reais e exportações sensíveis fora do Git.

## Trabalho no repositório

- Para tarefas independentes em paralelo, use uma branch e uma worktree por
  tarefa a partir de `origin/main`, salvo se o pedido indicar outra base.
- Confira `git status --short --branch` antes de editar. Preserve as alterações
  que já estavam na worktree.
- Teste o comportamento alterado e informe o que conseguiu verificar. Para
  mudanças no Compose, valide o arquivo com `docker compose config --quiet`
  usando valores de teste. Para workflows do GitHub Actions, rode `actionlint`.
- Use [Conventional Commits](.agents/skills/conventional-commits/SKILL.md) nos
  commits e títulos de pull request, por exemplo `fix(keycloak): correct issuer URL`.
  A coautoria do agente que contribuiu é opcional.

## Skills do projeto

As skills ficam em [`.agents/skills/`](.agents/skills/). Se o cliente não tiver
uma ferramenta de skills, leia o `SKILL.md` indicado e siga as referências locais.
Os diretórios `.claude/skills` e `.grok/skills` apontam para a mesma pasta.

- [pstack](.agents/skills/pstack/SKILL.md) orienta a investigação de falhas,
  simplificação, reexecução de operações e verificação do resultado.
- Use [grill-me](.agents/skills/grill-me/SKILL.md) quando o usuário pedir uma
  entrevista sobre um plano. A entrevista segue [grilling](.agents/skills/grilling/SKILL.md).
- Use [grill-with-docs](.agents/skills/grill-with-docs/SKILL.md) quando o pedido
  também incluir registro de decisões. Combine `grilling` com
  [domain-modeling](.agents/skills/domain-modeling/SKILL.md) para o glossário
  em `GLOSSARY.md` e as decisões em `docs/adr/`.

Se não houver delegação disponível, investigue os fatos no próprio repositório.
Se o modelo escolhido falhar, consulte o usuário antes de trocar de modelo.

As cópias do [pstack](https://github.com/cursor/plugins/tree/main/pstack)
e das [skills de Matt Pocock](https://github.com/mattpocock/skills) estão
versionadas com suas [licenças](.agents/licenses/) e revisões no
[`skills-lock.json`](skills-lock.json). Para restaurar as skills externas,
use `npx skills@1.11.0 install --frozen-lockfile --agent codex` com Node.js
22.20 ou superior. As skills locais `pstack` e `conventional-commits` ficam no Git.
