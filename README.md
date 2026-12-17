# kc-lab

Laboratório de Keycloak

## Revisão de pull requests com OpenCode

Dois workflows do GitHub Actions rodam o [OpenCode](https://opencode.ai) v2
neste repositório:

| Workflow | Gatilho | O que faz |
| --- | --- | --- |
| `.github/workflows/opencode-review.yml` | `pull_request`, `workflow_dispatch` | Revisa o diff do PR e publica um comentário de revisão. Instala a CLI do OpenCode v2. |
| `.github/workflows/opencode-bot.yml` | comentário inline com `/oc` | Responde no thread do comentário. Usa [`dceoy/opencode-action`](https://github.com/dceoy/opencode-action). |

O modelo é configurado por variável e há um modelo de fallback. A revisão
automática tenta o fallback em runtime; o bot resolve o fallback na
configuração, porque a action de terceiros aceita um único `model`.

### Configuração mínima

1. Crie o environment **`opencode-review`** em *Settings → Environments*.
   Não adicione *required reviewers*, ou todo PR vai esperar aprovação manual.
2. Adicione as variáveis no environment (ou em *Settings → Secrets and
   variables → Actions → Variables*):

   | Variável | Obrigatória | Padrão |
   | --- | --- | --- |
   | `OPENCODE_MODEL` | não | `opencode/deepseek-v4.1-flash-free` |
   | `OPENCODE_FALLBACK_MODEL` | não | `opencode/big-pickle` |
   | `OPENCODE_VERSION` | não | `2.2.3` |
   | `OPENCODE_MAX_MINUTES` | não | `15` |
   | `OPENCODE_SERVICE_ACCOUNT_ID` | não | já vem no workflow |

3. Em *Settings → Actions → General → Workflow permissions*, marque
   **Read and write permissions** — o job que publica a revisão precisa de
   `pull-requests: write`.

A autenticação da revisão automática usa troca de token OIDC contra o OpenCode
Console, com uma service account. Nenhuma chave de API de longa duração fica
armazenada no repositório.

Modelos `opencode/*-free` não exigem créditos. Modelos pagos exigem créditos no
workspace da service account.

Documentação completa — variáveis, modelos disponíveis, modelo de segurança,
formato da revisão e troubleshooting: **[docs/opencode-review.md](docs/opencode-review.md)**.
