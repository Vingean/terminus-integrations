# Terminus

Turn selected notes into a plan, compare a draft with agreed terms and prepare a handoff for human review. This edition uses only text you choose to supply. It contains four skills, with no scripts, hooks, project connection or analytics. No Terminus sign-in is needed.

## Install in Claude Code

```text
/plugin marketplace add Vingean/terminus-integrations
/plugin install terminus-by-vanaris@vanaris-terminus
```

## Try it

Select a Terminus skill in a supported Claude session, then include the relevant passages in the same message.

| Skill | What to ask | What to check |
| --- | --- | --- |
| plan | Turn these notes into tasks. | Unknown owners, missing dates and dependencies stay visible. |
| check | Compare this draft with this approved brief. | Each mismatch appears beside its source. Check all amounts, times and omissions yourself. |
| handoff | Prepare a brief for the designer. | Review the audience, version and open questions before copying. |
| review | Compare this evidence with these acceptance checks. | Missing proof stays unresolved. A person makes the decision. |

If a skill is missing, check the plugin is enabled and start a new standard chat. You can also ask for a plain text comparison directly. Nothing here retrieves live project status, sends the handoff or accepts a result. To stop using the skills, disable or uninstall the plugin in your client.

## Privacy

Use only text you are allowed to share with your assistant. Remove credentials and private details first. Claude may process names and roles in the text you select. The plugin sends no data to Vanaris or other services and stores nothing itself. Host processing and retention settings apply. Copies can persist after you remove a plugin. For help, describe the issue and client version without including project content.

[Plugin privacy](https://github.com/Vingean/terminus-integrations/blob/main/plugins/terminus/PRIVACY.md) · [Support](https://terminus.vanaris.com/contact)
