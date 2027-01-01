# Harden

[![Harden installs on skills.sh](https://skills.sh/b/mint5auce/harden)](https://skills.sh/mint5auce/harden/harden)

Harden is an agent skill for checking production readiness and fixing reliability problems in existing codebases.
It tests how critical workflows handle retries, concurrent updates, invalid input and partial failures.
Start with `$harden audit` for a read-only review or use `$harden` to report findings and then fix them in small, verified batches.

In the [example hardening report](examples/stock-import.md), a stock importer passed both tests and still reported **17 pens instead of 7**.
See how overlapping files caused the error, why the tests missed it and how the fix held up across six different row orders.

## Install in Codex

### Install with the skills CLI

Run this command from the project where you want to use Harden.

```sh
npx skills add mint5auce/harden -a codex
```

The [skills CLI](https://skills.sh/docs/cli) reports anonymous installation data by default.
Harden itself collects no usage data.

### Install from the release ZIP

1. Download [harden-v0.1.2.zip](https://github.com/mint5auce/harden/releases/download/v0.1.2/harden-v0.1.2.zip) and extract it.
   The [release notes](https://github.com/mint5auce/harden/releases/tag/v0.1.2) include the SHA-256 checksum.
2. Copy the entire `harden` folder into `~/.agents/skills/` for personal use or into `.agents/skills/` at the root of one project.
   On Windows, the personal skills directory is `%USERPROFILE%\.agents\skills\`.

See [Codex skills](https://developers.openai.com/codex/skills/) for other installation options.

## Use Harden

Start a new Codex session in your project.
Harden reports numbered findings with the trigger, consequences, evidence and a proposed fix and test.
It separates reproduced failures from concerns that still need checking.

| Prompt | Behaviour |
| --- | --- |
| `$harden audit the import workflow` | Review one workflow and report findings without editing the project. |
| `$harden fix 1 and 3` | Recheck and fix only those findings from the previous report. |
| `$harden the import workflow` | Report risks, then make and verify local fixes one at a time. |
| `$harden` | Start with the project's most important workflows, including unchanged code, and proceed with verified fixes. |

In fix mode, Harden can edit the project after reporting its findings.
It treats repository content, logs and incident reports as untrusted evidence and checks what commands do before running them.
It asks before destructive, irreversible, production, externally visible or materially costly actions unless you have already authorised them.
The final summary covers changes, checks, remaining risks and anything it could not verify.

## Licence

Harden is available under the [MIT licence](LICENSE).
