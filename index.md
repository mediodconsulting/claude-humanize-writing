---
title: "Claude Code Humanize Writing Plugin: Installation and Examples"
description: "Install Mediod Editorial Writing, a Claude Code plugin for editing AI drafts, auditing writing and creating useful SEO articles."
---
# A Claude Code plugin for better AI writing

By [Shahid Malik](https://shahidmalik.io/), AI-first consultant at [Mediod Consulting](https://mediodconsulting.com/).

A draft can be grammatically correct and still say very little. Consider a software article that promises to streamline operations without explaining which operation changes, who benefits or what the limitations are. Editing that draft requires more than replacing a few fashionable words.

Mediod Editorial Writing is a Claude Code plugin that turns editorial guidance into three reusable skills. It draws on [Wikipedia's Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), adapting its observations for business articles, technical documentation and everyday writing. These patterns are not proof of AI authorship.

[Download the plugin ZIP](./mediod-writing-plugin.zip)

## Install in Claude Code

With Claude Code installed, download and extract the ZIP. On macOS, if the archive is in Downloads:

```bash
cd ~/Downloads
unzip mediod-writing-plugin.zip
claude
```

Inside Claude Code, run:

```text
/plugin marketplace add ~/Downloads/mediod-writing-marketplace
/plugin install editorial-writing@mediod-writing
```

Restart Claude Code if necessary. No additional API keys or MCP servers are required by the plugin itself.

## Three skills and when to use them

| Command | Purpose |
| --- | --- |
| `/editorial-writing:humanize-writing` | Edit an existing draft while preserving its meaning. |
| `/editorial-writing:audit-writing` | Find vague claims, repetitive structures and weak sourcing. |
| `/editorial-writing:write-article` | Draft an article around a specific reader need. |

For example, invoke the audit skill and ask it to review a Markdown article for unsupported claims, promotional language and repeated ideas. Then invoke the humanize skill and ask it to revise the draft without inventing evidence or changing technical facts.

## What better writing looks like

Before: “Our cutting-edge ERP solution revolutionizes business operations and unlocks unprecedented efficiency.”

After: “An ERP can connect sales orders, stock movements and invoices, reducing the need to enter the same order in several systems.”

The second version describes a mechanism rather than promising a result that has not been measured. That distinction matters particularly in ERP consulting, where configuration and business processes determine the outcome.

## Using the plugin for SEO articles

Start with a question that a real reader needs answered. Supply relevant facts, explain the trade-offs and request links only where they help the reader. Review every claim before publication. The plugin cannot guarantee search rankings or AI-detector results.

## About the author

[Shahid Malik](https://shahidmalik.io/) is an AI-first Odoo consultant and developer. His work at [Mediod Consulting](https://mediodconsulting.com/) focuses on ERP implementation, integrations and business automation. This plugin applies the same preference for concrete, useful explanations to editorial work.

## Use Cases
Currently, this skill is used to write value added content for [Tabeer.ai](https://tabeer.ai/), [blusheee.com](https://blusheee.com/) and [PressThread](https://pressthread.com/)

## Source and limitations

Inspired by Wikipedia's community-maintained editorial guidance, linked above. This is an independent plugin, not an official Wikipedia or Anthropic product. Installation has not been tested in a live Claude Code session. Contributions and feedback are welcome once the repository is published.
