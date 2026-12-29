# Hami skills by Boston Health AI

Agent skills and a Claude Code plugin for building on Hami, the clinical intake and Scribe platform by Boston Health AI.

| Skill | Use it to |
| --- | --- |
| `hami-start` | Start here: say "let's get started with Hami" and choose between setting up a group, the avatar, a persona spec and connecting a system |
| `hami-partner-api` | Call the Hami partner API: send a patient visit as a FHIR R4 bundle, handle errors and go live |
| `hami-webhooks-and-embeds` | Receive the intake summary and Scribe webhooks, and embed Hami intake and Scribe in your app |
| `hami-group-setup` | Guide a clinic through setting up a Hami group and putting Hami intake on its website |
| `clinical-persona-spec-hkn` | Scope a patient intake persona with a clinician through the Clinical Persona Spec interview |

## Install

By installing these skills you agree to the [Hami Skills License](LICENSE.txt).

Any agent that supports skills:

```bash
npx skills add Boston-Health-AI/hami-skills
```

Claude Code, as a plugin:

```
/plugin marketplace add Boston-Health-AI/hami-skills
/plugin install hami@bostonhealth
```

The plugin also connects the Hami docs MCP server, which searches and reads the public docs. It needs no key.

To turn the plugin on for everyone in a project, see [Build with AI tools](https://docs.bostonhealth.ai/ai/agents-and-tools#claude-code-for-everyone-on-a-project).

Documentation: https://docs.bostonhealth.ai. Contact: engage@bostonhealth.ai.

Use fictional patient data only while you build and test. Never put real patient data or an API key in a prompt.

You may use these skills with Boston Health AI products and services. See [LICENSE.txt](LICENSE.txt).

This repository is a read-only mirror. The skills are maintained with the Hami developer docs and copied here automatically, so changes made here are overwritten.
