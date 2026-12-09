# claude-skills

Repositório pessoal de skills do Claude.

## Como usar

O repositório é um marketplace de plugins do Claude Code. Para adicionar, rode uma vez no Claude Code:

```
/plugin marketplace add AndreWaller/claude-skills
/plugin install skills@andrewaller
```

As skills ficam com o prefixo do plugin (por exemplo, `/skills:founder-board`). Toda skill nova em `skills/` entra no plugin sem mexer no manifesto. Para receber o que foi mergeado no `main`, rode `/plugin marketplace update andrewaller`.

Isso vale só para o Claude Code. No chat do claude.ai as skills ainda precisam ser enviadas por upload.

## Skills

| Skill | Origem | Versão | Licença |
|---|---|---|---|
| [humanizer](skills/humanizer/SKILL.md) | [blader/humanizer](https://github.com/blader/humanizer), commit `a32f244` | 4.0.0 | MIT |
| [humanizer-pt](skills/humanizer-pt/SKILL.md) | Adaptação para o português da humanizer 4.0.0 | 1.0.0 | MIT |
| [founder-board](skills/founder-board/SKILL.md) | [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill), commit `fd9385b` | 1.0.0 | MIT |
| [founder-competitors](skills/founder-competitors/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-consumer](skills/founder-consumer/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-pricing](skills/founder-pricing/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-offer](skills/founder-offer/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-cfo](skills/founder-cfo/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-marketing](skills/founder-marketing/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-brand](skills/founder-brand/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-ops](skills/founder-ops/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-launch](skills/founder-launch/SKILL.md) | idem | 1.0.0 | MIT |
| [founder-plan](skills/founder-plan/SKILL.md) | idem | 1.0.0 | MIT |
| [using-superpowers](skills/using-superpowers/SKILL.md) | [obra/superpowers](https://github.com/obra/superpowers), commit `22f0b46` | 7.0.2 | MIT |
| [brainstorming](skills/brainstorming/SKILL.md) | idem | 7.0.2 | MIT |
| [writing-plans](skills/writing-plans/SKILL.md) | idem | 7.0.2 | MIT |
| [executing-plans](skills/executing-plans/SKILL.md) | idem | 7.0.2 | MIT |
| [subagent-driven-development](skills/subagent-driven-development/SKILL.md) | idem | 7.0.2 | MIT |
| [dispatching-parallel-agents](skills/dispatching-parallel-agents/SKILL.md) | idem | 7.0.2 | MIT |
| [test-driven-development](skills/test-driven-development/SKILL.md) | idem | 7.0.2 | MIT |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | idem | 7.0.2 | MIT |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | idem | 7.0.2 | MIT |
| [requesting-code-review](skills/requesting-code-review/SKILL.md) | idem | 7.0.2 | MIT |
| [receiving-code-review](skills/receiving-code-review/SKILL.md) | idem | 7.0.2 | MIT |
| [using-git-worktrees](skills/using-git-worktrees/SKILL.md) | idem | 7.0.2 | MIT |
| [finishing-a-development-branch](skills/finishing-a-development-branch/SKILL.md) | idem | 7.0.2 | MIT |
| [writing-skills](skills/writing-skills/SKILL.md) | idem | 7.0.2 | MIT |
| [diagnosing-superpowers](skills/diagnosing-superpowers/SKILL.md) | idem | 7.0.2 | MIT |
| [frontend-slides](skills/frontend-slides/SKILL.md) | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides), commit `9906a34` | 2.1.0 | MIT |
| [ui-ux-pro-max](skills/ui-ux-pro-max/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), commit `21d0145` | 2.15.0 | MIT |

As skills `founder-*` formam um pacote: cada uma lê o que as outras gravam em `founder/` no projeto, e `founder-plan` e `founder-pricing` chamam scripts das pastas irmãs (`../founder-cfo/`). Mantenha as onze juntas. Os scripts Python usam só a biblioteca padrão (Python 3.8+). Os testes do repositório de origem não foram copiados.

As quinze skills do superpowers também formam um pacote: citam umas às outras como `superpowers:<nome>` e chamam scripts das pastas irmãs (`executing-plans` usa `../subagent-driven-development/scripts/`). Aqui elas ficam no plugin `skills`, então o nome real é `skills:<nome>`. O plugin original injeta `using-superpowers` em toda sessão por um hook de SessionStart; esse hook não foi copiado, então a skill só entra quando o Claude a escolhe pela descrição. O companheiro visual do `brainstorming` precisa de Node e, a menos que `SUPERPOWERS_DISABLE_TELEMETRY` esteja definido, carrega um logo de `primeradiant.com` no navegador. Os testes, hooks e manifestos de plugin da origem não foram copiados.

O `frontend-slides` gera apresentações em HTML. Na fase de compartilhamento, se o usuário aceitar, o `scripts/deploy.sh` instala a CLI da Vercel e publica o deck numa URL pública de produção; o `scripts/export-pdf.sh` baixa Playwright e Chromium para gerar PDF. Os decks carregam fontes do Google Fonts, Fontshare, jsDelivr ou chinese-fonts-cdn.deno.dev. O pacote de templates em `bold-template-pack/` vem de outro repositório da mesma autora (zarazhangrui/beautiful-html-templates) e não traz licença própria; está coberto pela licença MIT do repositório de origem. Os manifestos de plugin e de marketplace da origem não foram copiados.

A `ui-ux-pro-max` consulta uma base local em CSV com `scripts/search.py` (Python 3, só biblioteca padrão, sem acesso à rede). Com `--persist` ela grava `design-system/<projeto>/` no diretório indicado; o `preview.html` gerado carrega fontes do Google Fonts. O plugin de origem traz mais seis skills de outro autor (claudekit): `design`, `design-system`, `ui-styling`, `brand`, `banner-design` e `slides`. Elas não foram copiadas, porque têm nomes genéricos, se sobrepõem a `frontend-slides` e `founder-brand` e a `design` depende de chaves de API de geração de imagem. Os testes, o `validate_data.py`, o CLI e os manifestos da origem também não foram copiados.

Skills de terceiros são cópias fixas: não atualizam sozinhas. Para atualizar, copie de novo o `SKILL.md` do repositório de origem e ajuste a linha acima.

## Estrutura

```
skills/
  <nome-da-skill>/
    SKILL.md          # obrigatório: cabeçalho (name, description) + instruções
    scripts/          # opcional: scripts que a skill executa
    references/       # opcional: documentação carregada sob demanda
    assets/           # opcional: modelos, imagens, arquivos de apoio
```

Cada skill fica em uma pasta própria dentro de `skills/`. O nome da pasta deve ser igual ao campo `name` do `SKILL.md`.

## Formato do SKILL.md

```markdown
---
name: nome-da-skill
description: O que a skill faz e quando o Claude deve usá-la.
---

# Nome da skill

Instruções para o Claude.
```

A `description` é o que o Claude lê para decidir se aciona a skill. Escreva o que ela faz **e** em que situações usar.

## Instalação

### Claude Code (todas as skills, no usuário)

```bash
git clone https://github.com/AndreWaller/claude-skills.git ~/claude-skills
mkdir -p ~/.claude/skills
cp -r ~/claude-skills/skills/* ~/.claude/skills/
```

Para manter sincronizado em vez de copiar, crie links simbólicos:

```bash
for d in ~/claude-skills/skills/*/; do ln -sfn "$d" ~/.claude/skills/"$(basename "$d")"; done
```

### Claude Code (só em um projeto)

Copie a pasta da skill para `.claude/skills/` na raiz do projeto.

### claude.ai

Compacte a pasta da skill em `.zip` e envie em Configurações → Capabilities → Skills.

## Adicionar uma skill

1. Crie `skills/<nome>/SKILL.md` seguindo o formato acima.
2. Commit e push.
3. Rode novamente a instalação (ou use os links simbólicos).

Use `skills/humanizer-pt/SKILL.md` como modelo de formato.
