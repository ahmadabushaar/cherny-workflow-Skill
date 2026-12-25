# Cherny Workflow

![12 habits, one skill](assets/banner.png)

Turns a rough task into a strong brief for an AI agent, using the 12 habits Boris Cherny, creator of Claude Code, [shared on X](https://x.com/bcherny/status/2135821781680509089) on 23 December 2026.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-EN-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

> **Unofficial.** A paraphrased summary, not made or endorsed by Boris Cherny or Anthropic.

## What it does

- **Brief a task.** It raises the goal, states the outcome, defines a check, fills in missing context and suggests a routine if the task repeats.
- **Review how you work.** It compares your habits with the 12 and returns the three gaps worth fixing first.

It also keeps one rule of its own: deleting, publishing, sending and paying always need your approval.

## The 12 habits

Each link opens the original post, where you can also see his own examples, screenshots and video.

1. [Work in Projects](https://x.com/bcherny/status/2135821783450460597) and hand over large tasks
2. [Run everything in the cloud](https://x.com/bcherny/status/2135821785723757018)
3. [Use auto mode](https://x.com/bcherny/status/2135821787854422273) instead of confirming each command
4. [Give Claude a way to check its work](https://x.com/bcherny/status/2135821789733499201)
5. [Use routines](https://x.com/bcherny/status/2135821792099041602) for upkeep
6. [Say what you want](https://x.com/bcherny/status/2135821793848156191), not how to do it
7. [Connect your tools](https://x.com/bcherny/status/2135821795576156378) through MCP
8. [Write down principles](https://x.com/bcherny/status/2135821797371326959) for product, design and security
9. [Automate code review](https://x.com/bcherny/status/2135821799330050445) and PR upkeep
10. [Optimize toward a number](https://x.com/bcherny/status/2135821801209184764)
11. [Ask for explanatory videos and artifacts](https://x.com/bcherny/status/2135821803000156538)
12. [Ask for things you think are too hard](https://x.com/bcherny/status/2135821804933611812)

How to apply each one: [references/12-habits.md](references/12-habits.md)

## Example

You write:

> Check my website for broken links.

The skill turns it into:

```
Goal: No broken links on the site, and new ones get caught.
Sources: sitemap.xml and the site's repository
Scope: every internal and external link; fix the cause, not only the link
Check: crawl again after the fix and report 0 errors
Repeat: weekly
Ask me before: deleting pages or publishing changes
```

## Example prompts

> Brief this the Boris way: our tests fail at random

> Review how I use Claude Code and tell me the three biggest gaps

> Make this task bigger: speed up the start page

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot and more):

```bash
npx skills add ahmadabushaar/cherny-workflow-Skill
```

**Manually**, for Claude Code:

```bash
git clone https://github.com/ahmadabushaar/cherny-workflow-Skill.git ~/.claude/skills/cherny-workflow
```

**Claude.ai / Claude Desktop:** download this repo as a ZIP and upload it in the Skills settings.

**Any chat LLM:** paste `SKILL.md` into the custom instructions and attach `references/12-habits.md`.

Some habits (Projects, Tag, auto mode, `/code-review`) are Claude features. The briefing method works with any agent.

## Credits and license

The ideas come from [@bcherny](https://x.com/bcherny). The wording, the briefing steps and the banner are ours. The MIT license covers this repository, not the original posts. Claude and its mascot belong to Anthropic.

<div dir="rtl">

## بالعربي

سكل بتحوّل أي مهمة لطلب قوي لوكيل الذكاء الاصطناعي، على طريقة Boris Cherny صانع Claude Code: هدف كبير، وطريقة فحص، وسياق كامل. وفيها كمان تراجع طريقة شغلك وتعطيك أهم 3 نواقص.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar).
