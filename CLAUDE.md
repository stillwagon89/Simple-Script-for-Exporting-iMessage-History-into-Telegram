# Simple Script for Exporting iMessage History into Telegram

Two Python scripts: `imessage_to_telegram.py` exports an iMessage 1:1 conversation from macOS, `telegram_import.py` imports it into Telegram via the Telethon API.

## Custom Commands

### `/xiaohei`

Generates 4–8 hand-drawn 16:9 article illustrations featuring the Xiaohei character via Canva.

**Usage:**
```
/xiaohei path/to/article.md
```
or paste article text directly after the command.

**Output:** Saves illustrations and a shot list to `assets/<article-slug>-illustrations/`.

**Source:** Command file is at `.claude/commands/xiaohei.md`.

To make this command available globally across all Claude Code projects, copy it to your user config:
```bash
cp .claude/commands/xiaohei.md ~/.claude/commands/xiaohei.md
```

**Note on image quality:** Canva's `infographic` design type is the closest semantic match but may skew more polished than the original hand-drawn sketch aesthetic. For closer style fidelity, use the filled prompt template from `ian-xiaohei-illustrations/references/prompt-template.md` with ChatGPT/DALL-E instead.

## Skill Reference Files

The `ian-xiaohei-illustrations/` directory contains the original Codex skill this command was adapted from. Use these files as reference for the visual style, character design, and composition rules — the `/xiaohei` command embeds all of this content, so you do not need to read them at runtime.

```
ian-xiaohei-illustrations/
├── SKILL.md                     # Original Codex skill definition
├── agents/openai.yaml           # Codex agent config
└── references/
    ├── style-dna.md             # Visual style rules and color palette
    ├── xiaohei-ip.md            # Character design guide
    ├── composition-patterns.md  # 8 layout patterns + metaphor method
    ├── prompt-template.md       # Image generation prompt template
    └── qa-checklist.md          # Quality check and iteration rules
```
