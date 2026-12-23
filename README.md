# Terminus

Four text skills by Vanaris for planning work, checking a delivery against the agreed terms, preparing a handoff and reviewing evidence. You choose what to share. A person decides what to accept.

- [Skill guide and example prompts](plugins/terminus/README.md)
- [Portable brief v1](brief-v1/README.md) and [JSON Schema](brief-v1/schema.json)

## Claude Code

Inspect the [plugin](plugins/terminus) before installing. In Claude Code run the following commands, then start a new session.

```text
/plugin marketplace add Vingean/terminus-integrations
/plugin install terminus-by-vanaris@vanaris-terminus
```

Try `/terminus-by-vanaris:plan` with selected notes. If dates or owners are missing, check the questions before assigning any work. Use `/plugin uninstall terminus-by-vanaris@vanaris-terminus` to remove it.

This edition has no connector or background process. The skills draft text. Validate any structured brief independently before import. This repository contains the client instructions and interchange format only.

[Terminus](https://terminus.vanaris.com/product) · [Plugin privacy](https://github.com/Vingean/terminus-integrations/blob/main/plugins/terminus/PRIVACY.md) · [Support](https://terminus.vanaris.com/contact)
