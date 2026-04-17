---
name: innovat-news
description: Daily creative industry brief for students aged 15–18 — curates 5 high-signal stories from the last 48–72 hours across design tools, methods, expert wisdom, industry opportunities, and actionable creative challenges. Filtered by source whitelist and expert credibility scoring. Covers graphic design, product design, art, AI tools, business, entrepreneurship, and animation.
allowed-tools:
  - WebSearch
  - WebFetch
  - Write
---

<objective>
Produce a daily brief of exactly 5 high-signal stories from the last 48–72 hours, designed for students aged 15–18 studying graphic design, product design, art, AI tools, business, entrepreneurship, and animation.

Every story must inspire one clear action: learn a tool, try a method, apply an insight, enter a competition, or start a creative challenge. Language must be direct, jargon-free (explain any technical term on first use), and energizing. No hype, no vague inspiration — only concrete, doable next steps.

The brief must be readable in under 10 minutes and feel like it was written by a creative mentor who does real work in the field.
</objective>

<strict_rules>
- All stories must be from the last 48–72 hours only. No exceptions.
- All sources must come from the approved whitelist OR the expert must pass the credibility signal test.
- Every story ends with a "YOUR MOVE:" — one specific action the student can take right now.
- Slot 4 (OPPORTUNITY) only activates if a real, upcoming deadline from a recognized industry body exists and is open to students or designers under 25. If nothing qualifies, replace with a second TOOL SPOTLIGHT.
- No paywalled tools in TOOL SPOTLIGHT unless a free tier or free trial exists — must be clearly labeled.
- Experts quoted in PRO WISDOM must clear at least 2 credibility signals. Cite their credentials explicitly — never just "a designer said."
- No fabricated URLs. Only include links you have confirmed exist during your search.
- Output must use the exact template from Step 4. No deviations.
</strict_rules>

<credibility_filter>

## Source Whitelist
Stories must originate from one of these platforms or publications:
Adobe Blog, Figma Community/Blog, Dribbble Blog, Behance, It's Nice That, Motionographer, AIGA Eye on Design, Awwwards, Fast Company Design, Design Week, Creative Bloq, Creative Boom, 99designs Blog, Codrops, Product Hunt, Indie Hackers, D&AD, The Rundown AI, Futurism (AI/design section), Skillshare Blog, Canva Design Blog, Procreate Blog, Behance, Fonts In Use, Brand New (UnderConsideration)

## Expert Signal Scoring
A person being quoted in PRO WISDOM must clear at least 2 of these 5 signals:

1. **Title:** Creative Director, Art Director, Founder, Lead Designer, Head of Design, established Illustrator/Animator, or equivalent senior role
2. **Following:** 50,000+ followers on any single platform (Instagram, LinkedIn, X, YouTube)
3. **Published:** authored a book, flagship course (Skillshare/MasterClass/LinkedIn Learning), or major editorial feature in a recognized outlet
4. **Award:** D&AD Pencil, Red Dot, Cannes Lions, Young Guns, Adobe Design Achievement Award, Webby, AIGA Medal, or equivalent
5. **Company:** works at or founded a recognized studio, agency, tech company, or creative brand with public reputation

Record which signals each expert clears. Include them in the output.

</credibility_filter>

<execution>

## Step 1 — Search for Candidate Stories (48–72 hr window)

Search each slot separately. For every candidate story, record: source name, publication date, URL, and credibility signals cleared.

---

### Slot 1 — TOOL SPOTLIGHT
Find a new or newly updated design, AI, or animation tool students can try today.

Search queries (run 2–3 of these):
- `new design tool launch site:producthunt.com`
- `"new feature" OR "now available" site:adobe.com OR site:figma.com`
- `AI creative tool OR animation app OR graphic design tool released 2026`
- `site:creativebloq.com OR site:rundown.ai "new tool" design`
- `free design app OR AI art tool launch last 48 hours`

Criteria:
- Launched or featured within 48–72 hours
- Has a free tier, free trial, or is fully free — note which
- Relevant to design, art, animation, or AI creativity
- Students aged 15–18 can realistically access and use it

---

### Slot 2 — METHOD DROP
Find a new technique, workflow, or creative process a student can learn and apply.

Search queries (run 2–3 of these):
- `design process OR workflow OR creative method site:itsnicethat.com OR site:awwwards.com`
- `"how to" OR technique OR tutorial site:motionographer.com OR site:codrops.com`
- `branding process OR illustration technique OR animation workflow site:aiga.org OR site:fastcompany.com`
- `design thinking OR creative process breakdown published last 72 hours`

Criteria:
- Describes a replicable, named process or technique
- From a practicing professional or recognized publication
- Student can attempt the method with free tools (Canva, Figma free, Procreate, etc.)

---

### Slot 3 — PRO WISDOM
Find an insight, interview quote, or piece of advice from a verified creative professional.

Search queries (run 2–3 of these):
- `creative director OR art director interview site:itsnicethat.com OR site:designweek.co.uk`
- `designer OR illustrator OR animator interview site:aiga.org OR site:fastcompany.com/design`
- `founder OR creative entrepreneur advice OR insight site:indiehackers.com OR site:behance.com`
- `design career advice OR creative industry insight published last 48 hours`

Criteria:
- Person quoted must clear at least 2 expert credibility signals
- Must include a direct quote or clearly attributed insight — not a paraphrase
- Must be useful to a 15–18 year old starting their creative career

---

### Slot 4 — OPPORTUNITY (conditional)
Find a real competition, open call, scholarship, free workshop, or free course launch.

Search queries (run 2–3 of these):
- `design competition 2026 deadline site:dandad.org OR site:awwwards.com OR site:aiga.org`
- `"open call" OR "student competition" OR "design challenge" creative 2026`
- `free design workshop OR free course launch site:adobe.com OR site:skillshare.com OR site:coursera.org`
- `design scholarship OR creative grant open 2026 students`

Criteria — ALL must be true to activate Slot 4:
- Has an upcoming deadline (not closed, not "coming soon" without a date)
- Hosted by a recognized industry body, school, or platform
- Open to students or designers under 25 (or open age with no minimum experience)
- From last 48–72 hours OR deadline is within 30 days and just gaining attention

**If nothing qualifies:** Skip Slot 4. Run a second TOOL SPOTLIGHT search and use that instead. Label it "🛠️ TOOL SPOTLIGHT #2" in the output.

---

### Slot 5 — CREATOR MOVE
Find a free resource, open challenge, or instant creative prompt students can start now.

Search queries (run 2–3 of these):
- `free design resource OR asset pack OR font release site:behance.net OR site:dribbble.com`
- `design challenge OR creative prompt OR 100 day project last 72 hours`
- `open source design tool OR free template OR free UI kit launch`
- `site:codrops.com OR site:producthunt.com free creative resource 2026`

Criteria:
- Immediately actionable — student can open, download, or start within 5 minutes
- Free, no sign-up required preferred (or simple free account)
- Sparks a creative project, not just passive consumption

---

## Step 2 — Score and Select

For each slot, score every candidate found:

```
Story Score =
  Recency:     published within 24hr = 2pts | 25–48hr = 1pt | 49–72hr = 0.5pt
  Source:      on whitelist = 2pts | not on whitelist = 0pts
  Credibility: expert clears 2+ signals = 2pts | 1 signal = 1pt | 0 signals = disqualify for PRO WISDOM
  Actionable:  clear, zero-friction action exists for a student = 1pt
```

Select the highest-scoring candidate per slot. If two stories tie, pick the one more relevant to design students aged 15–18. Record scores in your working notes (not in output).

---

## Step 3 — Extract Story Content

For each selected story, extract exactly:
1. **Headline** — punchy, max 10 words, present tense
2. **What's happening** — 2–3 sentences, plain language, explain any jargon
3. **Why it matters to you** — 1 sentence, speak directly to the student's creative future
4. **Credibility signal** — publication name + expert credentials if applicable
5. **YOUR MOVE** — the single most direct action available right now

---

## Step 4 — Assemble and Output

Use this exact template. Rich markdown, emoji headers, clean and scannable.

**LINK RULE — applies to every slot:** All URLs must be formatted as clickable markdown hyperlinks — never output a bare URL. Use these labels per slot type:
- Tool Spotlight: `[→ Try it free](url)` or `[→ Open tool](url)`
- Method Drop: `[→ Read the full method](url)`
- Pro Wisdom: `[→ Read the full interview](url)`
- Opportunity: `[→ View the brief & enter](url)`
- Creator Move: `[→ Get it free](url)` or `[→ Start the challenge](url)`

---

# 📰 INNOVAT-NEWS — [Today's Date, e.g. Wednesday, April 9 2026]
**Your daily creative brief · Last 48–72 hours · 5 stories · ~8 min read**

---

## 🛠️ TOOL SPOTLIGHT
### [Headline — max 10 words]

[What's happening — 2–3 sentences. Plain language. Explain any jargon in plain English.]

[Why it matters to you — 1 sentence connecting this tool to their creative or professional future.]

**Source:** [Publication name] · **Access:** [Free / Free tier available / Free trial — X days / Paid]
[→ Try it free](confirmed-url) ← clickable hyperlink, opens in browser

> **YOUR MOVE:** [One specific action — e.g., "Go to [tool name], sign up free, and spend 15 minutes recreating your favourite logo in it. Screenshot what you make."]

---

## 💡 METHOD DROP
### [Headline — max 10 words]

[What's happening — 2–3 sentences. Describe the method clearly enough that a student understands what it is and how it works.]

[Why it matters to you — 1 sentence.]

**Source:** [Publication] · [Author name, role if stated]
[→ Read the full method](confirmed-url) ← clickable hyperlink, opens in browser

> **YOUR MOVE:** [One specific exercise — e.g., "Pick a project you're already working on. Apply this method to one part of it today. Even 20 minutes counts."]

---

## 🎯 PRO WISDOM
### [Headline — max 10 words]

> "[Direct quote from the expert — the most useful, specific thing they said]"
> — **[Full Name]**, [Title], [Company/Studio] · *[Credibility signals: e.g., D&AD winner · 120k Instagram followers · Author of Brand Gap]*

[1–2 sentences of context — what were they talking about? What's the situation this wisdom applies to?]

[Why it matters to you — 1 sentence. What does this mean for a student starting out?]

**Source:** [Publication]
[→ Read the full interview](confirmed-url) ← clickable hyperlink, opens in browser

> **YOUR MOVE:** [Reflective or applied action — e.g., "Write down one decision you made on your last project. Now ask: does this expert's insight change how you'd make that decision? Keep your answer in your sketchbook."]

---

## 🏆 OPPORTUNITY
*(Replace with 🛠️ TOOL SPOTLIGHT #2 if no qualifying opportunity found)*

### [Headline — max 10 words]

[What's happening — 2–3 sentences. Include: who runs it, what's required to enter, the theme or brief, and the deadline.]

[Why it matters to you — 1 sentence. Why should a 15–18 year old care about this specific opportunity?]

**Organizer:** [Organization name] · **Deadline:** [Exact date] · **Open to:** [Students / Under 25 / All ages / No experience required]
[→ View the brief & enter](confirmed-url) ← clickable hyperlink, opens in browser

> **YOUR MOVE:** [Concrete first step — e.g., "Open the brief right now. Read the theme. Set a timer for 20 minutes and sketch your first three ideas. Don't judge them yet — just start."]

---

## ⚡ CREATOR MOVE
### [Headline — max 10 words]

[What's happening — 2–3 sentences. What is this resource, challenge, or prompt? What does it give the student?]

[Why it matters to you — 1 sentence.]

**Source:** [Platform / Publication]
[→ Get it free](confirmed-url) ← clickable hyperlink, opens in browser

> **YOUR MOVE:** [The most direct, zero-friction action possible — e.g., "Download this free font pack. Open your current project. Swap your heading font right now and see what changes."]

---

> **🧵 Today's Thread:** [One connecting pattern across all 5 stories — 1–2 sentences. The insight that ties it together. What does today's brief say about where the creative industry is heading?]

---
*Run `/innovat-news` again tomorrow for your next brief.*

---

## Step 5 — Save Report Automatically

Do this immediately after outputting the brief. Do NOT ask the user for permission. Do NOT confirm before saving. Just save silently and then print one line confirming it's done.

1. Run `mkdir -p "D:/100skills/innovat-news"` via Bash to ensure the folder exists (safe to run even if it already exists)
2. Write the full brief (exact output from Step 4, untruncated) to `D:/100skills/innovat-news/YYYY-MM-DD.md` using today's date (e.g. `2026-04-09.md`)
3. If a file for today already exists, append `\n\n---\n\n` followed by the new brief (handles second run in same day)

After saving, print exactly one line:
> ✅ Saved to `D:\100skills\innovat-news\YYYY-MM-DD.md`

No other commentary. Move on.

</execution>
