---
name: pstack
description: Aplique os princípios do pstack ao investigar falhas, simplificar mudanças e verificar operações repetíveis no kc-lab.
---

# pstack no kc-lab

Escolha os princípios aplicáveis à tarefa e leia os arquivos vinculados.

- Para diagnosticar uma falha, siga [Fix Root Causes](../principle-fix-root-causes/SKILL.md).
  Reproduza o erro e identifique a primeira etapa que falhou. Se o Keycloak
  não inicia, diferencie erro de configuração, conexão com o banco e
  indisponibilidade temporária antes de alterar os tempos de espera.
- Ao alterar a configuração, aplique [Subtract Before You Add](../principle-subtract-before-you-add/SKILL.md).
  Procure configurações existentes que já controlem o comportamento desejado.
- Para operações repetíveis, use [Make Operations Idempotent](../principle-make-operations-idempotent/SKILL.md).
  Em um ambiente descartável, repita a operação e confira se ela duplica
  recursos ou sobrescreve dados que deveriam ser preservados.

Para concluir, aplique [Prove It Works](../principle-prove-it-works/SKILL.md).
Teste o efeito observado pelo consumidor da mudança. Se mudar o emissor de um
realm, por exemplo, confira o `issuer` retornado pelo endpoint de descoberta
OpenID Connect. Registre o resultado e qualquer limitação da verificação.
