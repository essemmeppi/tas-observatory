---
name: briefing
description: Draft the weekly or monthly TAS Observatory Briefing email from the initiatives added in the period — pick the most interesting public-sector initiatives across topics and geographies, cluster similar ones, name emerging topics, write it in STE100-style plain English, and save it to data/briefings/. Use for "/briefing weekly", "/briefing monthly", or any request to draft the Briefing.
---

# Briefing draft

The Briefing is the email that subscribers of the Agentic State Observatory get
every Friday (weekly) and on the last Friday of each month (monthly). You write
the **first draft**. A human edits it and sends it with Gmail mail merge. You
never send it to subscribers.

Arguments: `weekly` or `monthly`, and optionally a run date `YYYY-MM-DD`
(default: today, Europe/Rome). The run date is the Friday the Briefing goes out.

## 1. Get the data

```bash
python scripts/briefing_data.py --period <weekly|monthly> [--date YYYY-MM-DD] > /tmp/briefing.json
```

It returns:
- `window`: the days covered (by `date_added`).
- `records`: every initiative added in the window, with full fields and a `card`
  link to its page on the Observatory.
- `stats`: shares of layers, types and status, now vs the baseline; first-time
  countries; mean autonomy level; top providers.
- `baseline_records`: short versions of the records from the previous 8 weeks
  (weekly) or 3 months (monthly).
- `previous_briefings`: the last few drafts of the same period type.

Read all of `records`. Skim `baseline_records` and `previous_briefings`.

If `records` is empty, write a two-line draft that says the period was quiet and
links the Observatory, and stop.

## 2. Select the initiatives

Target: **6 bullets weekly (5–7 at most), 6–8 theme bullets monthly.**

The readers are executives. They scan the list by country. Each weekly bullet
is about **one country** (see section 5). The monthly bullets are themes (see
section 5).

Favour, in this order:
1. **Public-sector agency.** A government body designs, buys, regulates, or
   deploys. Vendors may appear as providers.
2. **Real substance.** Deployments, pilots, rules, and procurements beat vague
   announcements. Higher `status` and a concrete `novelty` beat a press-release
   line.
3. **Novelty for this audience.** A first in a country, a new kind of task given
   to an agent, a new governance tool, unusual autonomy.

Exclude or push down:
- **Vendor-led stories.** For example, "OpenAI launches X for governments" or
  "Microsoft offers agents to public sector". The test: is the `organisation` a
  company, and does the company sell the thing? If yes, leave it out. You can
  mention it in one clause inside a trend only when it shows a real shift.
- Items that a previous briefing already covered, unless there is a real new
  development (say what is new).
- Opinion pieces and warnings with no initiative behind them, unless they
  support an emerging topic.

Diversity rules for the final list:
- **Geography:** one bullet per country, and no country twice. Try to
  include more than one continent. Include the Global South when the data has it.
  Mention first-time countries from `stats.first_time_countries` when they are
  worth it.
- **Topic:** no two single-item bullets with the same main layer, if a good
  alternative exists. Mix types (deployment, strategy, regulation, procurement).

**Clustering.** Weekly: do not put two countries in one bullet. When two or
more records from different countries describe the same kind of move, pick the
strongest one for a bullet. Name the others, with links, in the reflection.
Two records from the same country can share a bullet when they are the same
story (for example, Milan and Porcia in Italy). Monthly: the theme bullets are
clusters by design (see section 5).

## 3. Find what is changing

This becomes the **reflection** that follows the list: short prose that
explains what is happening and why. Keep it short: executives read the bullets
first and the reflection only if it is fast. Do this step before you finalise
the list, because the themes you find can change which items earn a bullet. Use two
kinds of evidence:

- **Emerging topics (the main part).** Read the descriptions and novelty fields.
  Find the one theme (two at most) that comes up again and again in this window, more than in
  `baseline_records`. For example: AI-driven cyber attacks on public bodies and
  agent-based defence; citizen-facing agents that act, not only answer;
  liability rules for agent errors; agents in procurement. These themes do not
  have to match a taxonomy value. Name the theme in plain words, say how many
  records show it and where, and give one concrete example. If
  `previous_briefings` already named the theme, say whether it is growing,
  stable, or fading.
- **Watchlist: agentic flooding (always check).** Agents that act for citizens
  or firms send large volumes of requests, complaints, applications or
  comments to public systems. Examples: the US CFPB complaint surge (2025),
  partly from agents filing for users. Look for it in every window: records
  on volume spikes, duplicate or fake submissions, identity checks for
  agents, or bodies that close or restrict a channel. When a record shows it,
  give it priority in the reflection, even if it is a single record and
  outside the bullets. The editor calls it "agentic flooding" and links
  https://arxiv.org/abs/2608.16603 on the term the first time it appears.
- **Prefer the signal to the summary.** The best reflection names one
  development that readers should worry about or watch, with a concrete
  number and one open question. Do not write a paragraph that only groups
  the bullets. Connect the themes to each other — the reflection is one
  argument about the period, not a list of observations.
- **Numbers (supporting).** Use `stats` only when a shift is large and makes
  sense, for example "half of this week's records deal with agent governance, up
  from about a third". Do not list statistics for their own sake. A weekly
  window is small, so do not build a claim on one or two records.

Claim only what the records support. Do not say "first ever" or "global trend"
unless the data shows it. Your view is welcome but must stay close to the data.

## 4. Write it — STE100 at 75%

Apply ASD-STE100 Simplified Technical English, relaxed:

Keep:
- Sentences of 20 words or fewer. Paragraphs of 4 sentences or fewer.
- Active voice. Clear subject: who does what.
- One idea per sentence.
- Simple, common verbs ("uses", "starts", "lets", "checks"), not nominalisations
  ("the utilisation of", "the implementation of").
- Same word for the same thing throughout.
- No idioms, hype, or marketing language: no "game-changer", "revolutionise",
  "landscape", "unlock", "harness", "leverage", "cutting-edge", "delve".

Relax:
- Domain words are fine: agentic, procurement, interoperability, LLM, sandbox,
  autonomy level, and organisation names.
- The approved-word dictionary does not apply. Use the clearest normal word.
- An em dash (—) is fine to join a short clause.

Register: plain, calm, precise — an AI lab writing for public servants, not a
LinkedIn post. No emoji, no exclamation marks.

## 5. Shape

This is the format the editor sends. Copy it exactly. Do not add headings.

### Weekly

```
Subject: The Agentic State: <the main theme or strongest item, ≤ 9 words>

Hi @name ,

[Optional personal line]

This week the Observatory collected <N> new initiatives from <M> countries. Here are the most interesting ones:

- *<Country>* — <what was done, by whom, 2–3 short sentences, with a link on the initiative words.>
- …

<Reflection: 1–2 short paragraphs, about 60–120 words in total.>

You can explore all <N> new initiatives on the [Observatory](https://observatory.agenticstate.org). If you know an initiative we're missing, [share it](https://docs.google.com/forms/d/e/1FAIpQLSczJv31D_EVUrYIFAdkywg1SqzevayWAPUIYa8dynKtbw6nrg/viewform) with us.

Have a good weekend,
Simone
```

Rules:
- Keep `@name` (the mail-merge tag) and `[Optional personal line]` as they are. The editor
  fills them in. Do not write a personal line yourself.
- `<N>` is the number of `records`. `<M>` is the number of distinct countries in
  `records`.
- Each bullet starts with the country name in italics, then an em dash. Use the
  country, not the city or the agency: *Brazil*, not *Paraná*. For the EU, use
  *European Union*. A US state goes under *United States*.
- After the dash, lead with the actor and the action: "The Public Procurement
  Service built 10 AI agents…". Put the link on the words that name the
  initiative, in the first sentence. One link per bullet, two only when the
  same country has a second record on the same story.
- Give a concrete number when the record has one (users, hours, cases, money,
  dates).
- Reflection: one theme, with the links to other-country records that support
  it. It can end with one open question. It must not repeat the bullets.

### Monthly

```
Subject: The Agentic State: <Month> Brief

Hi @name ,

Here is our monthly digest from the Observatory. In <Month> we collected <N> initiatives from <M> countries, <K> of them for the first time. Here are the most important ones.

- *<Theme in a few words>* — <Country A> <link> did X. <Country B> <link> did Y. <Country C> <link> did Z.
- …

<Paragraph 1: numbers. Compare the main layer or type shares with the previous month, for example "In October, 25% of records were regulation. In November, this share fell to 17%.">

<Paragraph 2: the one change of the month that is easy to miss, with 2–3 linked examples and the next problem it creates.>

You can explore all <N> new initiatives on the [Observatory](https://observatory.agenticstate.org). If you know an initiative we're missing, [share it](https://docs.google.com/forms/d/e/1FAIpQLSczJv31D_EVUrYIFAdkywg1SqzevayWAPUIYa8dynKtbw6nrg/viewform) with us.

Simone
```

Rules:
- 6–8 theme bullets. Each theme has 2–4 countries, one sentence each.
- In the theme bullets, the link goes on the country name.
- `<K>` comes from `stats.first_time_countries`. Leave the clause out if it is 0.
- The editor adds any PS. Do not write one.

Target length: weekly about 300–400 words; monthly about 500–650 words.

## 6. Check before you finish

Go through the draft again:
- Every bullet traces to a record in `records`. Every number traces to `stats`
  or a count you made from `records`.
- No vendor-led item in the bullets.
- Weekly: each bullet starts with *Country* —, and no country appears twice.
- Country and layer diversity rules hold.
- The frame (greeting, count sentence, closing, sign-off) matches section 5 word for word.
- The reflection is 1–2 short paragraphs (weekly) and does not repeat the bullets. If a sentence in the
  reflection only restates a bullet, cut it or make it a broader point.
- Every sentence has 20 words or fewer. Fix the long ones.
- Look for any banned words or passive voice. Fix them.

## 7. Output

1. Save the draft as `data/briefings/<run-date>-<period>.md` (Markdown, the
   links as `[name](card)`). Below a `---` line at the end, add a short
   "Editor notes" section: the records you nearly picked and why you left them
   out, and any vendor-led items you excluded. The editor uses this to swap
   items.
2. Show the draft in the conversation. Do not post or send it anywhere unless
   the person (or the routine prompt that called you) asks for that.
