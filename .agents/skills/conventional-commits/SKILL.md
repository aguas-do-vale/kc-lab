---
name: conventional-commits
description: Prepare mensagens de commit e títulos de pull request do kc-lab com Conventional Commits e coautoria opcional do agente em uso.
---

# Commits e pull requests

Leia o diff correspondente à mensagem. Antes de criar um commit, confira
`git diff --cached` e `git diff --cached --check`. Inclua apenas os arquivos
da tarefa. Se o pedido for só uma sugestão de mensagem, entregue o texto.

Siga [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
Use `tipo(escopo): resumo` ou `tipo: resumo`. Escreva o resumo no imperativo
em inglês, como no histórico do projeto. Use o mesmo formato no título do PR.

- Escolha `feat` para funcionalidades e `fix` para correções.
- Para manutenção, escolha `build`, `chore`, `ci`, `docs`, `perf`, `refactor`,
  `revert`, `style` ou `test` conforme o efeito principal da mudança.
- Em mudanças incompatíveis, use `!` antes dos dois-pontos no commit e no PR,
  como em `feat(auth)!: require HTTPS for redirect URIs`. Explique a migração
  em um rodapé `BREAKING CHANGE: ...`.

## Coautoria opcional

Preserve o autor configurado no Git. Se houver contribuição de Codex, Claude
Code, OpenCode, Grok Build ou Cursor, use a identidade fornecida pelo agente
em uso. Omita o rodapé se desconhecer o e-mail ou se o cliente já adicionar a
mesma coautoria. Não atribua o commit a agentes que não participaram.

Separe o rodapé da mensagem com uma linha em branco, como neste exemplo com Codex.

```text
ci(release): draft release notes for main

Co-authored-by: Codex <noreply@openai.com>
```

Após o commit, confira o assunto e os rodapés com `git log -1 --format=%B`.
