---
name: briefing
description: Draft the weekly or monthly TAS Observatory Briefing email from the initiatives added in the period — pick the most interesting public-sector initiatives across topics and geographies, one country per bullet, add a short commentary on the week's themes (tracked over time in data/briefings/themes.md), write it in STE100-style plain English, and save it to data/briefings/. Use for "/briefing weekly", "/briefing monthly", or any request to draft the Briefing.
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

Read all of `records`. Skim `baseline_records` and `previous_briefings`. Then
read `data/briefings/themes.md`, the log of themes from earlier Briefings (see
step 3).

If `records` is empty, write a two-line draft that says the period was quiet and
links the Observatory, and stop.

## 2. Select the initiatives

Target: **6 bullets weekly** (5–7 is fine), **6 themed bullets monthly**.

Favour, in this order:
1. **Public-sector agency.** A government body designs, buys, regulates, or
   deploys. Vendors may appear as providers.
2. **Real substance.** Deployments, pilots, rules, and procurements beat vague
   announcements. Higher `status` and a concrete `novelty` beat a press-release
   line. Prefer records with a number in them (cases handled, time saved,
   budget, users).
3. **Novelty for this audience.** A first in a country, a new kind of task given
   to an agent, a new governance tool, unusual autonomy.

Exclude or push down:
- **Vendor-led stories.** For example, "OpenAI launches X for governments" or
  "Microsoft offers agents to public sector". The test: is the `organisation` a
  company, and does the company sell the thing? If yes, leave it out.
- **Records from outside the window.** Every bullet and every linked record
  comes from `records`. Never bring in an older record, even a strong one.
- Items that a previous briefing already covered, unless there is a real new
  development (say what is new).
- Opinion pieces and warnings with no initiative behind them.

**Weekly: one country per bullet.** Each bullet is one country and, normally,
one record. Do not group countries under a theme heading in the weekly. Two
exceptions, both used sparingly:
- Two records from the same country can share a bullet ("OPM also answers
  retirement questions with a phone agent").
- One closely related record from a second country can follow in the same
  bullet, as a last sentence that starts with that country ("Singapore also
  uses agents on defence: …"). At most one or two bullets per week do this.

The cross-country pattern does not go in the bullets. It goes in the commentary
(step 3). So when three countries make the same move, give the best one a
bullet, and name the other two in the commentary with their links.

Diversity rules for the list:
- **Geography:** no country twice. More than one continent. Include the Global
  South when the data has it. Use first-time countries from
  `stats.first_time_countries` when they are worth it.
- **Topic:** mix layers and types (deployment, strategy, regulation,
  procurement). Not more than two bullets on the same topic.

**Monthly: themed clusters.** The monthly is the place for clusters. Each
bullet has a short theme in bold, then 3–4 countries, each with one clause and
its link.

## 3. Find the themes of the week

The **commentary** follows the list. It is short, and it is what readers come
for: it names the one or two themes that the week's records show. Do this step
before you finalise the list, because the themes can change which records earn
a bullet.

**Read the themes log first.** `data/briefings/themes.md` lists every theme
that an earlier Briefing named, with the dates and the records. For each
candidate theme this week, check the log:
- **A new theme** — a kind of move that the log does not have. Say what is new
  about it. Example from a sent Briefing: "agents also started to spend money
  for people, and governments are preparing for it".
- **A theme that returns** — say so, and say what changed since last time:
  "Last week, the main story was agents that broke rules. This week,
  governments are answering with binding rules." A theme that returns for
  several weeks is becoming important. That is itself the finding — do not
  drop a theme only because an earlier Briefing named it.
- Prefer a new theme when the week has a real one. When it does not, a
  returning theme with a new development is better than a weak new theme.

How to find a theme: read the descriptions and novelty fields. Look for the
same kind of move in several records, more than in `baseline_records`. A theme
needs at least two or three records in the window. Themes do not have to match
a taxonomy value. Name the theme in plain words.

Evidence in the commentary:
- Name the countries and link the records. The commentary can, and often
  should, use records from the window that have **no bullet** — this is where
  the other members of a pattern go.
- Numbers from `stats` are optional. Use at most one, and only for a large
  shift that makes sense ("Regulation records rose to 35% of the week, from
  14%"). Most weeks need none. A weekly window is small.

Claim only what the records support. Do not say "first ever" or "global trend"
unless the data shows it.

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

Register: plain, calm, precise in the bullets. The commentary is a little more
personal: it speaks as "we" ("This week we see…") and can end on an open
question. No emoji. The editor adds the greeting, any personal line, and their
own asides in brackets — do not write those.

## 5. Shape

This is the shape of the Briefings that the editor sends. Follow it closely.

```
Subject: The Agentic State: <the week's theme or strongest item, ≤ 9 words>

This week the Observatory collected <N> new initiatives from <M> countries. Here are the most interesting ones:

• **<Country>** — <who did what, 1–3 short sentences, with one [linked phrase](card).>
• **<Country>** — …
(6 bullets)

<Commentary: 1–2 short paragraphs, 40–110 words in total. The themes from
step 3, with countries and links. Say if a theme is new or returns. End with
an open question when the records raise one.>

You can explore all <N> new initiatives on the [Observatory](https://observatory.agenticstate.org). If you know an initiative we're missing, [share it](https://docs.google.com/forms/d/e/1FAIpQLSczJv31D_EVUrYIFAdkywg1SqzevayWAPUIYa8dynKtbw6nrg/viewform) with us.
```

Rules for the shape:
- **Subject.** Always starts with "The Agentic State: ". Then the theme as a
  short phrase or a question ("Agents that book, refer and pay", "Who answers
  when an agent causes harm?"). Monthly: "The Agentic State: <Month> Brief".
- **No greeting, no sign-off.** The mail merge adds "Hi <name>," and the editor
  adds "Have a good weekend, Simone". Start at the intro line.
- **Intro.** The count sentence above, nothing more. Take N from
  `stats.records_in_window` and M from `stats.countries_in_window`. Monthly:
  "In <Month> we collected <N> initiatives from <M> countries, <K> of them for
  the first time. Here are the most important ones."
- **Bullets.** The country comes first, in bold, then an em dash. Use the
  country, not the city or agency ("**United Arab Emirates**", then "Dubai's
  utility DEWA…" in the sentence). After the dash, lead with the actor and the
  action. Link the phrase that names the thing ("[agents that stop improper
  payments](card)"), not the country. One link per record. Do not link raw news
  sources. Give one concrete number when the record has it.
- **Commentary.** Normal prose. No bullets, no sub-headings, no summary of the
  list. It may name a country from the list in passing, but its job is the
  pattern, mostly through records that have no bullet.
- **Monthly.** Six themed bullets (bold theme — countries with links), then
  2 paragraphs: one on how the month differs from the previous month (here the
  shares from `stats` are useful), one on a change that is easy to miss.

Target length: weekly 250–350 words; monthly 450–550 words.

## 6. Check before you finish

Go through the draft again:
- Every bullet and every link traces to a record in `records` (this window
  only). Every number traces to a record, to `stats`, or to a count you made.
- Every weekly bullet starts with a bold country. No country appears twice.
- No vendor-led item in the bullets.
- The commentary names a theme, says whether it is new or returning (checked
  against `themes.md`), and does not re-tell the bullets.
- Every sentence has 20 words or fewer. Fix the long ones.
- Look for any banned words or passive voice. Fix them.

## 7. Output

1. Save the draft as `data/briefings/<run-date>-<period>.md` (Markdown, the
   links as `[name](card)`). Below a `---` line at the end, add a short
   "Editor notes" section: the sources of the counts, the records you nearly
   picked and why you left them out (so the editor can swap), and the
   vendor-led items you excluded. Keep it under 250 words.
2. Update `data/briefings/themes.md`: for each theme in the commentary, add
   this run date and the record ids to the theme's entry, or add a new entry.
   Keep one entry per theme. If the editor later sends a different text, the
   sent text wins — the editor corrects the log.
3. Show the draft in the conversation. Do not post or send it anywhere unless
   the person (or the routine prompt that called you) asks for that.
