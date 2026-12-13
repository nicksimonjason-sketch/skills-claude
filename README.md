# Skills do Claude — Salomão

Backup e organização das skills **criadas por mim** no Claude (Claude Code / claude.ai).
Não inclui skills de terceiros, de plugins (ex.: superpowers, telegram) nem as skills nativas da Anthropic.

| Skill | Categoria | Para que serve |
|---|---|---|
| [aprimorar-prompt](aprimorar-prompt/SKILL.md) | Produtividade / IA | Reescreve qualquer instrução como prompt completo e escolhe o modelo mais econômico capaz de executá-la bem. |
| [gerar-despacho](gerar-despacho/SKILL.md) | Jurídico / ESDEP | A partir do número de um processo SEI da ESDEP, consulta a pasta "Processos SEI" no Drive e redige a minuta de despacho no padrão da ESDEP. |
| [gerar-resumo-faj](gerar-resumo-faj/SKILL.md) | Jurídico / FAJ | Quando sai uma nova pauta de sessão do FAJ no Drive, gera o "Resumo da Sessão" no padrão dos resumos anteriores. |

## Estrutura

Cada pasta contém o `SKILL.md` da skill (cabeçalho YAML com `name` e `description`, seguido das instruções).

## Como instalar / reutilizar

- **Claude Code (local):** copie a pasta da skill para `~/.claude/skills/<nome-da-skill>/`.
- **claude.ai:** em *Settings → Capabilities → Skills*, envie a pasta compactada em `.zip`.

## Observações

- Repositório **privado**: as skills citam pastas do Google Drive e rotinas de trabalho (ESDEP/SEI, FAJ).
- Não guardar aqui senhas, tokens ou chaves.
- Origem: cópias sincronizadas da conta claude.ai em 13/12/2026.
