# Skill Scout

A Claude Code skill that looks at what you worked on this week and recommends skills that fit. You get a short list and one paragraph on why. It never installs anything.

```
Skills for you this week
1. invoice-extractor: pulls line items from supplier PDFs into a spreadsheet.

Why these: you copied invoice totals by hand on three days this week...
```

## Install

Needs Python 3.9 or newer. There is nothing else to install.

macOS and Linux:

```bash
git clone https://github.com/somyo08/skill-scout ~/.claude/skills/skill-scout
```

Windows PowerShell:

```powershell
git clone https://github.com/somyo08/skill-scout "$env:USERPROFILE\.claude\skills\skill-scout"
```

Start a new session, then:

| Command | What it does |
|---|---|
| `/skill-scout` | Recommend now |
| `/skill-scout weekly` | Set up a weekly run in the Claude desktop app |
| `/skill-scout not OWNER/REPO` | Never suggest that one again |

Weekly runs need the desktop app open and the computer awake. After setting one up, press **Run now** once and allow the commands it asks for, so later runs do not wait for you.

## How it works

1. **Learn.** Reads the past week of local Claude Code sessions and prints a short redacted digest. It also counts active days over 8 weeks, so habits are not confused with one busy evening. Automated sessions are not treated as your requests.
2. **Search.** Looks in Claude's local plugin directory, GitHub and skills.sh, using a few generic words per need.
3. **Rank.** Drops results that miss the subject, are already installed by name, were shown in the last 8 weeks, or were rejected.
4. **Screen.** Claude reads the shortlist and removes anything that shares a word but not the purpose.
5. **Check.** Reads the files of what is left, in memory, for token cost, hooks, connectors and risky code. Nothing is run.
6. **Recommend.** Up to 5 picks. None is a normal answer.

The skill adds nothing to your normal sessions, because it only loads when it runs.

## Privacy

- Your sessions are read on your computer. The redacted digest is read by Claude, as any prompt is.
- Search words are sent to GitHub and skills.sh. Candidate repositories are downloaded from GitHub.
- A short profile and history are kept in `~/.claude/skill-scout/`. Delete that folder to forget everything.
- Redaction catches common keys, passwords, emails, links, paths and long numbers. It does not remove names of people or clients, so add those to `blocked_terms`.
- A search is only sent if every word is in `scripts/common-words.txt`, a list of ordinary words. Anything else is searched only in the local directory. This stops most private names, but not ones made of ordinary words.

## Settings and company policy

Optional, in `~/.claude/skill-scout/config.json`:

| Setting | Meaning |
|---|---|
| `sources` | Any of `directory`, `github`, `skills.sh`. Use `["directory"]` to send no search words out |
| `offline` | `true` makes no network requests at all. Candidates are then listed as not inspected |
| `allowed_owners` | Only suggest from these GitHub owners |
| `exclude_projects` | Skip sessions whose folder contains any of these words |
| `blocked_terms` | Always remove these words from the digest and refuse them in searches |

Administrators can put the same file at `/etc/skill-scout/config.json` or `C:\ProgramData\skill-scout\config.json`. It overrides the user's file, and invalid settings stop the run. `HTTPS_PROXY` and `SSL_CERT_FILE` are respected.

## Limits

- Checks are pattern-based. They are not a security review, so read a skill before you install it.
- Picks are matched to your work, not tried out on it.
- It sees only Claude Code sessions saved on this computer.
- It would rather stay silent than guess, so it sometimes misses a good match.
- A client name made of ordinary words, such as Apple or Shell, looks like any other word. Add such names to `blocked_terms`.

## Tests

```bash
python tests/test_scout.py
```

MIT licensed. Not affiliated with Anthropic.
