# Sequence Architecture, Triggers, Referrals and Reply Handling

Source: *Tech-Powered Sales* (Justin Michael and Tony Hughes, 2021), the book version of JMM plus contributors (Sam Nelson, Remington Rawlings, Lars Nilsson, Jason Bay, Bryan Kreuzberger, Ryan Reisert, Craig Elias). Paraphrased. Tool names and statistics are from 2021; use the numbers as defaults to test, not as benchmarks. Section 9 lists where the book is out of date or risky; read it before you ship anything.

## Contents
1. Choosing the sequence type (Rawlings sequence strategy)
2. Template sequences (Agoge, Freshworks, Spears 3-thread)
3. Touch counts and frequency by tier and seniority
4. Personalization at scale (tiers, persona baseline email, rules-based variants)
5. Trigger events and plays
6. Referrals and the waterfall
7. Multi-threading an account
8. Replies, signals and closing the loop
9. Out of date or risky in the book (read before using)

---

## 1. Choosing the sequence type
Route every lead to one sequence type first, then write copy. Priority: relational (any history with you) before transactional (cold), inbound or outbound.

| Type | Who goes in | Character |
|---|---|---|
| Outbound, executive | Top cold prospects, senior persona | Custom, researched first touch; lower frequency (section 3) |
| Outbound, champion | Top cold prospects, the likely internal champion | Custom first touch, persona value pitch |
| Inbound, executive / champion | Warm inbound leads | Faster, more touches (18-20); still persist |
| Engagement | Lower-level contacts at target accounts | Generic drip with content and soft CTAs; feeds the outbound tier when they engage |
| Qualifying ("in conversation") | Anyone who replied or answered but hasn't booked | Rep tasks every ~2 days instead of manual tracking |
| Nurture | Rejected or no response after a full sequence | Light, long-interval value touches to stay alive |
| Win-back | Closed-lost or considered-us-in-the-last-year | Opens with "you looked at us in the last year..." |

Within outbound and inbound, segment further: buying center → persona → role, one template set per role built on product marketing's value pitch. Build cadences for the top 3 personas only (the core skill's rule still holds).

## 2. Template sequences
Use these as starting shapes, then apply the JMM copy rules (spears, tap-outs, Venn on touch 3).

**Agoge (Sam Nelson, Outreach), 15 steps over 27 days**
| Step | Day | Touch | Automated |
|---|---|---|---|
| 1 | 1 | Manual email | No |
| 2 | 1 | LinkedIn follow | No |
| 3 | 1 | Call | No |
| 4 | 3 | Email reply (in thread) | Yes |
| 5 | 3 | Call | No |
| 6 | 4 | Call | No |
| 7 | 4 | Email reply | Yes |
| 8 | 7 | LinkedIn InMail | No |
| 9 | 10 | Call | No |
| 10 | 14 | New email (new thread) | Yes |
| 11 | 15 | Reply email | Yes |
| 12 | 17 | Reply email | Yes |
| 13 | 19 | Call | No |
| 14 | 21 | Call | No |
| 15 | 27 | Breakup email | Yes |
Nelson's point: most of a sequence's power is in the first email and its in-thread replies, so let reps customise the first email but make that customisation systematic. **Agoge + COMBO:** on days 1, 3 and 7 run a triple (call, voicemail, email within 90 seconds, always including the phone).

**Freshworks-style warm-up, 7 days of touches over 16**
Day 1 email + LinkedIn → Day 3 email → Day 6 follow-up 1 → Day 8 call + voicemail + email → Day 11 follow-up 2 → Day 13 follow-up 3 → Day 16 breakup. Warm up with email and social before the first call in week 2. Use for mid-tier accounts or where calling cold is unwelcome.

**Spears 3-thread (Justin Michael)**
- Thread 1: Day 1 spear (pain question, 2-3 reference customers, outcome, "are you the best person to talk to?") → Day 4 in-thread bump ("thoughts on this?") → Day 7 LinkedIn connect note (role + reference customers) → Day 11 LinkedIn follow-up (empathy opener, competitor proof).
- Thread 2 (new subject): Day 1 stat-led pain spear → Day 4 bump with one new result → Day 7 bump on the cost of doing nothing.
- Thread 3: Day 10 short customer video or proof story → Day 13 final bump ("checking one last time").
- Each thread is one value theme; 3-4 themes per campaign, A/B test the themes.

## 3. Touch counts and frequency
**Touches by lead tier (Nilsson & Henry):** tier 1 cold = 12, tier 2 cold = 16, warm inbound = 18, hot inbound = 20. Default campaign shape elsewhere in the book: 8-12 touches over ~30 days. Stop no earlier than 5 (core skill).

**Frequency by seniority** (one touch every N workdays, at the "shoulders" of the day for senior people):
| Seniority | Interval | Timing |
|---|---|---|
| C-suite | every 7-9 workdays | early morning or evening |
| VP / senior manager | every 4-6 workdays | shoulder periods |
| Team lead / senior staff | every 2-3 workdays | shoulders and work hours |
Rule: 8 touches in 14 days to a top executive makes you "dead to them". For the very top people, switch to manual, hyper-personal touches (a letter, a referral from inside) rather than a sequencer.

**When building a sequence, check:** total touches match the tier; no two automated touches to a senior person closer than their interval; at least one phone step in week 1 for tier 1 (unless you deliberately chose the warm-up shape); a clear breakup at the end.

## 4. Personalization at scale
**Tier the effort:** tier 1 (most valuable, most senior) = manual research, a personal first line tied to a business trigger, COMBO triples, possibly physical mail. Tier 2 = persona baseline email plus one researched line. Tier 3 = persona or vertical segment copy, fully automated.

**Relevance beats personal trivia.** A shared city or school with an off-target offer gets you marked do-not-contact. Every personal token must connect to the reason you're writing.

**Persona baseline email (Rawlings)** — only part [1] changes per person:
- [1] Intro: the trigger or attribute for this account or person.
- [a] Pain typical of the role.
- [b] Functional benefit: what literally changes in their operation.
- [c] Emotional benefit: how their week feels different.
- [d] Personal value: what they walk away with (credibility, promotion, an easier change).
- [e] Ask.
Keep it short; the framework fights brevity. For the first cold touch, use the JMM soft CTA with a tap-out. Rawlings' two-option "Tuesday afternoon or Wednesday morning?" ask suits warm or persona campaigns where the prospect has engaged.

**Rules-based variants ("liquid syntax")**: instead of stuffing custom fields, write a few segmented value props and let rules pick one per lead: persona, vertical, hiring, recent funding (expires after ~2 months), tech stack, new in role, location. Set an expiry on every time-bound rule so a stale trigger never fires. Fill missing fields with research, not guesses.

**Referral-trigger email (3 sentences):** [Referrer] suggested we speak about [their outcome]. → [Quantified result for a peer] with [less effort], and [why it matters now for them]. → Soft CTA. Does not describe the product.

**Intent-signal email:** observation of a real buying signal → what it suggests → a fresh point of view → offer to compare notes. Keep the signal general ("teams like yours are researching X") unless the prospect shared it; quoting surveillance-level detail reads as creepy.

**Copy checks from the book** (add to the core teardown):
- REPLY: Relevant results, Empathy, Personalization, Laser-focused, You-oriented (buyer is the hero).
- Readable in 20 seconds on a phone; first sentence's only job is to earn the second.
- Buyer-version "why": why they should care, not why you exist.
- Say thank you; no needy language ("just checking in", "hope you're well").
- Pattern interrupts must stay human and on-brand; copy ideas, not other people's words (overused lines like "appropriate person" are burnt).

## 5. Trigger events and plays
A trigger is a change that opens a buying window; an attribute (size, industry) is static. Rank triggers by power:
1. **Role change** (strongest): a decision maker joins a target or leaves a customer. New leaders are expected to change things.
2. **Change in results or strategy:** a missed quarter, new strategy, reorg, funding, M&A.
3. **Bad experience with the incumbent:** alluring but verify the pain outweighs the effort and risk of switching. Never underestimate the incumbent.
4. **Operating environment** (weakest): regulation, economy, competitors. Useful to shape the business case, less urgency.
Fastest path to a meeting: trigger (context) + referral (trust).

**Role-change cascade** (one move, four plays):
- Your supporter leaves for a new company → congratulate, offer help in the new role (new logo).
- Their replacement arrives → reach out, mention the work with the predecessor, offer quick wins (account defence, upsell).
- Ask the newcomer about their previous employer once trust exists (second new logo, if not a competitor).
- A rival's rep leaving your target account is also a trigger.

**Win-back and "where are they now":** pull closed-lost and past-year evaluators from the CRM into a win-back sequence; list every past customer user, find where they work now, and recruit them as champions there. "Users of today are decision makers of tomorrow."

**Choosing the reason to buy:** map the offer to make money, save money, reduce risk or stay compliant. Latent pain (a problem they don't know they have) drives interest; paint the better future rather than doom.

**Illumination questions** (Josh Braun): questions that expose a hidden cost and loosen the grip of the status quo ("how do you know what your best closers do differently?"). Give before you ask: share something useful first.

## 6. Referrals and the waterfall
- Ask when a customer expresses satisfaction, without saying "referral": "Who else struggles with what we solved together?" / "Who else should I be talking to?"
- Keep control: "Would it be okay if I let them know we spoke?" Then find the contact yourself rather than waiting for an intro email. Offer to ghostwrite the intro if they prefer to send one.
- Open with the referrer ("[Name] thought we should speak") and a point of view; cite the referrer's result if asked.
- Prove it: forward the thread or quote the referrer's message.
- In every reply flow: "If you're not the right person, who should I speak with?" On "not interested now": "Who do you know who's focused on [problem] right now?"
- **Waterfall (Kreuzberger):** email 3-4 stakeholders, each naming the others, so forwarding finds the decision maker. Anchor at the top, push for the meeting one layer down, and report findings back up to the senior person. Watch for getting stuck with a non-deciding analyst.

## 7. Multi-threading an account
- Map 5-8 stakeholders per target account (enterprise buying groups often exceed 10): the "CEO of the problem", the economic decision maker, the person above your contact, lateral peers, users.
- Enrol them at the same time, top-down, bottom-up and middle-out, each with role-specific copy. If one opts out, keep working the others (respect their own opt-out).
- Speak the language of leaders: outcomes and the business case in money.
- **Account-level stop rules:** pause every sequence in the account when anyone engages, books, is mentioned in a reply, or ownership changes. Never let automation email someone's colleague after they've asked you to stop contacting the company.

## 8. Replies, signals and closing the loop
**Replies are the new objections.** Answer every reply quickly, positive or negative. Classify: question/FAQ, buying signal, objection, referral, not now, opt-out. Draft responses with SPIN/AVQ (core skill) and always include the referral question when it isn't them.

**Signal → action:**
| Signal | Action |
|---|---|
| Profile view, connection accept, comment on your post | Nudge in thread or start a light sequence; name the signal naturally |
| Repeated engagement with your email or content | Triple: call, voicemail, email within 90 seconds |
| Passionate comment on a public thread | Outreach on that topic, playing back their words |
| Job change | Role-change cascade (section 5) |
Never "connect and sell": connect, give value, then ask.

**Terminal outcomes:** the goal of persistence is a real answer: yes, referral, not now, not interested, or remove me. Silence is the enemy.

**Negative reverse and close-the-file:** "I'm sensing driving [desirable goal] isn't a priority for [company] right now?" A breakup must be genuine: actually stop, help them qualify out, no neediness. Only cite a manager or internal reason if it's true.

**Testing:** build ~10 variants, keep the 2 winners, then riff (80/20). Test one variable at a time; judge by replies and meetings booked, not opens.

**Cold email troubleshooting (Jason Bay, 2021 benchmarks):**
- Low replies (under ~5-10% of prospects): add relevant peer results, lead with their challenge, one CTA, 3-5 sentences.
- Low meetings (under ~3-6% of prospects; the metric that matters): clearer CTA, call people who reply "not interested" to learn why.
- Open rates: treat as unreliable since Apple Mail Privacy Protection (2021); diagnose with replies and bounces instead.

## 9. Out of date or risky in the book (read before using)
- **Sending rules changed in 2024.** Gmail and Yahoo now require SPF, DKIM and DMARC alignment, one-click unsubscribe for bulk senders, and a spam-complaint rate under 0.3% (aim under 0.1%). Spreading volume across many lookalike domains and mailboxes to dodge limits is the pattern those rules target. Prefer smaller, better-targeted lists.
- **Open tracking is unreliable** (Apple MPP inflates opens; pixels hurt deliverability). Trigger triples on replies, link clicks, site visits or human signals, not opens alone.
- **LinkedIn:** scraping and automation tools break LinkedIn's user agreement (the hiQ case ended with hiQ found in breach and a settlement). Use Sales Navigator manually; no bots, no auto-connect, no auto-messaging.
- **Calls and texts:** US rules (TCPA and state laws) restrict autodialed calls and texts to mobiles without consent; parallel dialers and SMS steps need a compliance check. Many countries require consent for SMS/WhatsApp marketing.
- **Data and privacy:** "it's public, so it's fair game" doesn't satisfy GDPR, UK GDPR or similar laws. Know your lawful basis, honour opt-outs across every channel and tool, and include an easy way to stop contact.
- **Honesty:** no deliberate typos or fake "Re:"/"Fwd:" subjects to fake familiarity, no invented referrals or pretexts, no "social engineering" of junior staff to get past gatekeepers. Disclose AI-generated video or voice when it could be mistaken for you.
- **Statistics:** most figures in the book (reply-rate lifts, "10X meetings", 91% willing to refer) are unsourced or vendor claims. Don't quote them to prospects.
