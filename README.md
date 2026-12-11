# freelance-job-vetting — a Claude Skill

A [Claude Skill](https://docs.claude.com/en/docs/claude-code/skills) I use
daily when scanning freelance job boards. It teaches Claude (or any agent
that loads skills) to vet a job posting before applying:

- verify the **real proposal count** on the detail page (list pages lie),
- read the full body for **eligibility limits** — then verify again at the
  **application layer**, where forms quietly enforce restrictions the
  listing never showed,
- compute the **true net pay** from the body's settlement terms and the
  contract's actual fee, not the headline price,
- screen the **client** (payment verification, spend history, hire rate),
- filter against your own written hard constraints first.

Born from real losses: jobs that looked worldwide-open until the apply
form enforced a single-country location rule, headline budgets that
turned out to be per-item rates, and proposal counts that were off by 5x
between the list page and the detail page.

## Install

Copy the `freelance-job-vetting/` folder into your skills directory:

- Claude Code: `~/.claude/skills/freelance-job-vetting/SKILL.md`
- Or add this repository as a source in any agent that supports the
  Agent Skills format.

## License

MIT
