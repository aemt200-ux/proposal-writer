# proposal-writer

A free Claude Skill for freelance proposals: paste a client brief, call notes, or an email thread and it writes a one-page proposal you can send.

**[Install it free](#install)** · **[The paid kit, $15](https://aemt.gumroad.com/l/claude-skills-starter-kit?utm_source=github&utm_medium=referral&utm_campaign=github-readme)**


Claude skills are folders of instructions that Claude loads when your request matches them. This one holds a proposal structure a client can read in three minutes: what they asked for, what they get, options, timeline, what is not included, and the next step.

## What it does

Give it the brief. It writes one page with these six sections, in this order:

1. **What you asked for** - the client's goal in one or two sentences, in plain words.
2. **What you get** - the deliverables as a short list, each one a thing the client can hold, open, or publish.
3. **Options** - two at most, each with a price and a delivery date.
4. **Timeline** - real dates, including the checkpoints the client sees.
5. **Not included** - three to five lines, so the edges of the work are in writing.
6. **Next step** - one sentence naming what the client does to start.

It also carries rules that keep the page honest. It will not invent a price, a deadline, or a fact about the client. If the brief is missing something, it asks for it in one short list instead of guessing. If no budget was mentioned, it writes a range and says what the range depends on. It writes in your voice if you paste samples of your writing, and it leaves out promises about results, income, or rankings.

## Install

You need a Claude plan with skills turned on (on claude.ai that means code execution is enabled), or Claude Code.

**Claude in the browser or the desktop app**

1. Download `proposal-writer.zip` from this repository.
2. In Claude, open **Customize > Skills**, click **Add**, choose **Upload a skill**, and pick the ZIP.

**Claude Code**

```bash
git clone https://github.com/aemt200-ux/proposal-writer ~/.claude/skills/proposal-writer
```

That is the whole install. Restart Claude Code if it was already running.

## Use it

Paste the brief and ask for a proposal:

> Write a proposal from these notes. The client is a two-person design studio that needs a five-page site. Budget mentioned: around $2,000. They want it live before the end of the month.

## What you get back

> **What you asked for**
> A five-page site that explains your studio's work and takes project enquiries.
>
> **What you get**
> - Home, Work, Services, About and Contact pages, built for desktop and mobile
> - A contact form that emails each enquiry to you
> - A one-page guide for editing the text yourself
> - The design files, handed over at the end
>
> **Options**
> - A. Five pages, contact form, editing guide, design files. $2,000. Live by 29 March.
> - B. The same, plus a booking calendar and two case-study pages. $2,650. Live by 12 April.
>
> **Timeline**
> Start 2 March. First design look 6 March. Pages ready for your review 16 March. Live 29 March.
>
> **Not included**
> Copywriting beyond light edits. Photography. Paid ads. Changes after launch, unless quoted separately.
>
> **Next step**
> Reply with A or B and I will send the deposit invoice and the kickoff questions.

If the notes are thin, it asks for the missing facts before writing. If the client gave no budget, it writes a range with one recommendation instead of a single number.

## Change it

`SKILL.md` is a plain markdown file. Open it and edit anything: the section headings, the tone rules, the length limit, the example. The `description` at the top tells Claude when to use the skill, so keep it specific to proposals.

## The other four skills

This repository is free and is the whole proposal skill. If you want the rest, the paid kit on Gumroad, "Claude Skills for Freelancers: 5 Ready-Made Skills" ($15), has four more skills (invoice chaser, scope check, weekly client update, handover notes) plus a 10-page setup guide on how skills work and how to test one: https://aemt.gumroad.com/l/claude-skills-starter-kit?utm_source=github&utm_medium=referral&utm_campaign=github-readme

Nothing here needs the kit, and the kit is not needed to use this skill.

Not affiliated with Anthropic. Claude is a product of Anthropic.

## License

MIT. Use it, change it, and use what it helps you write.
