# Harden

Harden is an agent skill for finding and fixing reliability problems in existing projects.
It follows a workflow from user input to the final result, checks what happens when a step fails and ranks the findings by their impact on users.

For example, a stock importer might handle a repeated file correctly but count some adjustments twice when two files overlap.
Harden can reproduce the problem, show which rows caused the discrepancy and add a regression test before changing the importer.

## Install in Codex

### Install with the skills CLI

Run this command from the project where you want to use Harden.

```sh
npx skills add mint5auce/harden -a codex
```

The [skills CLI](https://skills.sh/docs/cli) reports anonymous installation data by default.
Harden itself collects no usage data.

### Install from the release ZIP

1. Download [harden-v0.1.1.zip](https://github.com/mint5auce/harden/releases/download/v0.1.1/harden-v0.1.1.zip) and extract it.
   The [release notes](https://github.com/mint5auce/harden/releases/tag/v0.1.1) include the SHA-256 checksum.
2. Find the `harden` folder containing `SKILL.md`, `LICENSE` and `agents/openai.yaml`.
   Copy that folder into `~/.agents/skills/` for personal use or into `.agents/skills/` at the root of one project.
   On Windows, the personal skills directory is `%USERPROFILE%\.agents\skills\`.

See [Codex skills](https://developers.openai.com/codex/skills/) for other installation options.

## Use Harden

Start a new Codex session in your project and use **`$harden audit`** for a read-only review.
Harden reports numbered findings with the trigger, consequences, evidence and a proposed fix and test.
It separates reproduced failures from concerns that still need checking.

| Prompt | Behaviour |
| --- | --- |
| `$harden audit the import workflow` | Review one workflow and report findings without editing the project. |
| `$harden fix 1 and 3` | Recheck and fix only those findings from the previous report. |
| `$harden the import workflow` | Report risks, then make and verify local fixes one at a time. |
| `$harden` | Start with the project's most important workflows, including unchanged code, and proceed with verified fixes. |

In fix mode, Harden can edit the project after reporting its findings.
It asks before destructive, irreversible, production, externally visible or materially costly actions unless you have already authorised them.
The final summary covers changes, checks, remaining risks and anything it could not verify.

## Licence

Harden is available under the [MIT licence](LICENSE).
