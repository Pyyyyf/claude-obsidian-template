# claude-obsidian-template

> Reusable scaffold for compounding AI knowledge bases with Claude + Obsidian.

Based on [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) by [@AgriciDaniel](https://github.com/AgriciDaniel).

## Create a New Vault from This Template

```bash
# With gh CLI
gh repo create my-wiki --template Pyyyyf/claude-obsidian-template --clone --public
cd my-wiki

# Or: click "Use this template" on GitHub, then clone
```

## One-Time Setup

```bash
bash bin/setup-vault.sh
```

Open the folder in Obsidian: **File → Open Vault → select this directory**.

Open Claude Code in the same folder. Type `/wiki`.

## Usage

Drop a source into `.raw/`, then in Claude Code:

```
ingest [filename]
```

Research a topic automatically:

```
/autoresearch [topic]
```

See `wiki/getting-started.md` for the full workflow.

## Vault Structure

```
.raw/           source documents (immutable)
wiki/           Claude-generated knowledge base
skills/         plugin skill definitions
scripts/        vault scripts (locking, transport, mode)
_templates/     Obsidian Templater templates
_attachments/   images and PDFs
```

## Skills

| Skill | Command |
|-------|---------|
| Ingest a source | `ingest [file]` |
| Auto-research | `/autoresearch [topic]` |
| Query the wiki | `query: [question]` |
| Health check | `lint the wiki` |
| Save session | `/save` |

Full reference: `WIKI.md`

## License

MIT — see [LICENSE](LICENSE).
