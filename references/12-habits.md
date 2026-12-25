# The 12 habits

Paraphrased from Boris Cherny's thread of 23 December 2026. Each number links to his original post.

| # | What he does | How to apply it |
|---|---|---|
| [1](https://x.com/bcherny/status/2135821783450460597) | Does about 95% of his work in Projects and 5% with Tag in Slack | Run a few projects with large tasks; the agent splits the work and comes back when it needs you |
| [2](https://x.com/bcherny/status/2135821785723757018) | Runs everything in the cloud | Keep local sessions for tasks that need your machine |
| [3](https://x.com/bcherny/status/2135821787854422273) | Uses auto mode for everything | Stop confirming each command; adjust wrong blocks with `/permissions` |
| [4](https://x.com/bcherny/status/2135821789733499201) | Gives Claude a way to check its work | Write a `verify` skill in `.claude/skills/`; several are fine |
| [5](https://x.com/bcherny/status/2135821792099041602) | Uses many routines | Schedule weekly upkeep: dead code, flaky tests, stale docs |
| [6](https://x.com/bcherny/status/2135821793848156191) | Says what he wants without prescribing how | Brief the agent as you would a coworker |
| [7](https://x.com/bcherny/status/2135821795576156378) | Connects his own tools through MCP | Let the agent see what you see: repos, chat, data, documents |
| [8](https://x.com/bcherny/status/2135821797371326959) | Keeps principles in the repo | Add `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`; a clear threat model prevents excess caution |
| [9](https://x.com/bcherny/status/2135821799330050445) | Automates code review, PR upkeep and approvals | Run `/code-review` with an effort level, or run it in CI |
| [10](https://x.com/bcherny/status/2135821801209184764) | Uses Claude to optimize | Set a target number and let it measure and iterate; needs habit 4 |
| [11](https://x.com/bcherny/status/2135821803000156538) | Asks for explanatory videos and interactive artifacts | Use them to understand a complex system before deciding |
| [12](https://x.com/bcherny/status/2135821804933611812) | Asks for things he thinks are too hard | Request the bigger version; if it fails, try again in a month or two |

## From his replies

- He no longer defines separate agents and lets Claude decide how to split the work.
- He is trying one project per product, plus temporary projects for single workstreams.
- If the agent does more than you asked, tell it not to and to remember that.
- Projects run in the cloud by default and can use your computer if you ask.
