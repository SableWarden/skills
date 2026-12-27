# SableWarden skills

[Polska wersja](README.pl.md) | [SableWarden](https://github.com/SableWarden/sablewarden) | [Security guides](https://github.com/SableWarden/sablewarden/blob/main/docs/README.md)

Your AI assistant writes your app. These skills teach it to protect the app too: what to check, in what order, how to repair it and what to leave alone. Free, for people who are not security experts.

| Skill | What it does | Say for example |
|---|---|---|
| **secure-my-app** | Finds holes in your code, proves them and repairs them: access to other people's data, leaked keys, Supabase and Firebase rules, injection, uploads, payments, AI features | "Check my app before the launch" |
| **stop-junk-accounts** | Refuses 12,000 throwaway email domains and makes mass sign ups expensive | "Somebody creates fake accounts" |
| **under-attack** | Finds out whether someone got in, keeps evidence, limits the damage, prepares the report | "Am I hacked?" |
| **set-up-sablewarden** | Puts [SableWarden](https://github.com/SableWarden/sablewarden) in front of your site, so you see who attacks it | "Install SableWarden on my server" |

## Install

**Claude Code**

```
/plugin install sablewarden --marketplace SableWarden/skills
```

**Cursor, Codex and other assistants that read skills**

```bash
npx skills add SableWarden/skills
```

**By hand:** copy the folders from `skills` to the place where your assistant looks for them, for example `.claude/skills` in your project.

Then just ask. The assistant chooses the skill by itself.

## Good to know

* The skills are plain text without programs. Read them before you install them, as you should with every skill.
* They tell the assistant to ask before it replaces a key, changes production data or takes a site offline, and to test attacks only on a local copy. An assistant can still make mistakes, so read a command before you approve it.
* The first three work without SableWarden. Only the last one installs it.
* A check by an assistant finds many common mistakes, not all of them. With payments or health data, also pay a person to look.
* The commands and code in the skills were tried. We also let two AI models, a stronger and a weaker one, work on a small app with about 17 planted holes, with the skills and without. **Both found and repaired nearly all of them even without the skill**, so do not expect more holes found. The clearest gain was with keys left in the Git history: without the skill the weaker model missed them in 3 of 4 tries, with it in none of 4. For SableWarden the difference was large: without the skill the assistants did not know it and could not set it up. This was one app and a few runs, not a scientific study.

Something is wrong or missing? Open an [issue](https://github.com/SableWarden/skills/issues).

Apache License 2.0. The list of throwaway domains comes from [disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains) (CC0 1.0).
