---
name: orca-setup
description: Prepara um repositório para trabalhar no Orca (ADE da Stably AI) com agentes em worktrees paralelas. Cobre registro e verificação da CLI (orca / orca-ide no Linux), orca.yaml, .worktreeinclude, diretórios compartilhados, instalação das skills oficiais e arquivos de memória (AGENTS.md/CLAUDE.md). Use ao configurar o projeto pela primeira vez, ao revisar a configuração do Orca ou quando uma worktree nova nasce sem dependências, .env ou abas padrão.
---

# Orca: configuração do projeto

Objetivo: qualquer worktree nova criada pelo Orca já nasce pronta para o agente trabalhar, com as mesmas regras para todo o time. Fonte de verdade: docs oficiais em https://www.onorca.dev/docs (espelho em `docs/site/content/docs/` do repo `stablyai/orca`).

## 1. CLI instalada e alcançando o app

- A CLI vem com o app desktop. Registre em **Settings → General → Orca CLI**.
- No Linux o comando é `orca-ide`, porque `/usr/bin/orca` é o leitor de tela GNOME Orca. Não use `command -v orca` no Linux para verificar.
- Verificação:

```bash
command -v orca && orca status --json          # macOS / Windows
command -v orca-ide && orca-ide status --json  # Linux
orca open --json                               # se o Orca não estiver rodando
```

## 2. Arquivos versionados na raiz do repo

Commitar `orca.yaml` e `.worktreeinclude` para o time compartilhar as regras. Segredos ficam nos arquivos ignorados que eles referenciam, nunca no YAML. Modelo em [templates/orca.yaml](templates/orca.yaml) e [templates/.worktreeinclude](templates/.worktreeinclude).

| Chave | Para que serve |
| --- | --- |
| `scripts.setup` | Roda na worktree nova (comando de instalação: **a definir por projeto**). |
| `scripts.archive` | Roda antes de arquivar/remover a worktree. |
| `setupAgentStartupPolicy` | `wait-for-setup` faz o agente esperar o setup terminar (padrão: `start-immediately`). |
| `defaultTabs` | Abas iniciais (`title`, `command`, `color`). Deixe a primeira sem `command`: o agente lançado ocupa essa aba. |
| `worktree.sharedDirectories` | Diretórios **gitignored e existentes** no checkout primário, compartilhados por link (ex.: `node_modules`, `.cache`). |
| `issueCommand` | Template de prompt para issues/PRs vinculados no composer. |

Armadilhas documentadas:

- YAML inválido **ou chave duplicada em qualquer ponto rejeita o arquivo inteiro**. Validar antes de commitar.
- Setup e `defaultTabs` são lidos do `orca.yaml` da **worktree nova**; `sharedDirectories`, `.worktreeinclude` e `scripts.archive` vêm do **checkout primário**. Mudou essas regras numa branch? Só valem depois de chegarem ao checkout primário.
- `.worktreeinclude` aceita só caminhos literais (sem glob nem negação), e só copia arquivos gitignored que existem.
- `setupRunPolicy` e `commandSourcePolicy` são configurações do app (Settings → Repository), não chaves do YAML.

## 3. Permissões dos agentes

- Os agentes seguem o modo de permissão configurado no próprio Orca. Esta skill não define nem altera esse modo.
- A própria documentação avisa: **worktree é checkout isolado, não sandbox de segurança**. O agente continua acessando arquivos e rede disponíveis ao processo, por isso as regras de ações destrutivas e externas do `AGENTS.md` valem em qualquer modo.

## 4. Skills oficiais do Orca

Instalar as skills oficiais (são stubs finos que carregam o guia da versão instalada):

```bash
npx skills add https://github.com/stablyai/orca --skill orca-cli
npx skills add https://github.com/stablyai/orca --skill orchestration
# headless (SSH, container, CI, orca serve):
orca skills install --skill orca-cli --skill orchestration
orca skills update --all --dry-run && orca skills update --all
```

Em `orca skills install`, o escopo padrão é global; `--local` instala só no projeto atual. Integração com Linear (`--skill orca-linear`): **a definir por projeto**.

## 5. Memória e hooks dos agentes

- O Orca não mexe em `AGENTS.md` (Codex) nem `CLAUDE.md` (Claude); são do agente. As regras de processo do projeto ficam no `AGENTS.md` (ver `AGENTS-snippet.md` desta pasta).
- Hooks em `.claude/` e `.codex/` do repo rodam quando o Orca lança o agente na worktree.
- Indicadores de status (trabalhando / esperando / pronto) dependem dos hooks gerenciados: `orca agent hooks status|on|off --json`. Lance agentes pelo seletor do Orca, não digitando o binário, para o status aparecer.

## Checklist de pronto

- [ ] `orca status --json` (ou `orca-ide`) responde.
- [ ] `orca.yaml` válido, sem chave duplicada, commitado.
- [ ] `.worktreeinclude` lista `.env` e configs locais necessárias.
- [ ] `orca-cli` e `orchestration` instaladas e atualizadas.
- [ ] `AGENTS.md` com o bloco de regras do processo Orca.
- [ ] Teste: criar uma worktree descartável, confirmar setup, `.env` e abas; remover.
