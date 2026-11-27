# Email, Cadence and Visual Prospecting Playbook (JMM)

This file is self-contained. It covers everything written or digital: spear emails, heuristics, sequences, bumps and nudges, visuals, video, reply handling and deliverability.

Core beliefs: without targeting, all is lost. Emails should look like text messages. Visuals beat words. Frequency matters as much as wording.

---

## 1. JMM Spear Format (checklist)
- Subject: 1–3 words, lowercase is fine (e.g., "growth").
- Body: no more than 3 sentences, under 50 words, ideally about 25.
- Line 3 is always a soft CTA with a tap-out, giving the reader an easy out. Canonical line: "If it makes sense to talk, how does your calendar look?"
- Reads like a text: no pleasantry opener, minimal or no salutation; all lowercase is an acceptable pattern interrupt.
- No images on the first email.

Spear anatomy (one sentence of proof plus a CTA):
1. Greeting with first name only.
2. "Based on how we help [direct competitor] drive [precise metric] with [specific capability], we could do a lot with [their company]."
3. Soft CTA with tap-out.
4. Sign off with initials.

## 2. Email Heuristics (mental shortcuts)
Run every draft through these:
- **BS alarm:** read it on your phone. Does anything sound salesy or fake?
- **Specificity:** precise numbers (37.5%) read as real; round numbers (40%) look like made-up ROI claims.
- **Social proof:** name an exact competitor (pitch Lyft's results to Uber), not a generic giant whose success the reader takes for granted.
- **Pain-fear emotional resonance:** words like "struggling with", "challenged by", "stressed out".
- **Left brain/right brain:** combine logic (data) with emotion and imagery.
- **Brevity:** under 50 words, even under 25.
- **Soft CTA** with a tap-out, not hard time-slot asks ("15 or 30 min Tues/Wed?").
- **Humor** where appropriate.

## 3. Relevance at Scale Beats Personalization
- Lead with business value and relevance, not personal details pulled from social profiles.
- Sources: a quote from the prospect; priorities in the 10-K or 10-Q.

## 4. Message and Cadence Building (process)
1. **Won Sales Analysis:** study why stakeholders bought in your region's biggest deals.
2. Pull the titles of the stakeholders on those accounts from Salesforce and LinkedIn.
3. Write SPEARS: hyper-concise, text-like messages.
4. Add visual prospecting with product marketing assets.
5. Use Occam's Razor to pick the 3 most resonant personas in each vertical, and build one cadence per persona. Add custom sequences only if needed.
6. Go 5–20 touches deep.

## 5. Why Go Deep: Sequence Reply Data (credited to Outreach.io)
A 12-step, 20-day sequence produced 4,796 total replies:
- Step 3: 1,675 replies. This is where most reps give up.
- Step 8: +1,836 replies. 90% of reps never get here.
- Step 12: +1,285 replies. Without this many touches, reps would miss over 20% of replies.

Sample high-touch channel mix from the same source:
- Day 1: manual email, plus a phone call
- Day 2: LinkedIn InMail
- Day 7: phone call, plus SMS
- Day 20: phone call, plus auto email

### Recommended default JMM cadence (one way to apply the above; adjust as needed)
| Day | Channel | Touch |
|---|---|---|
| 1 | Call + voicemail + email (triple) | Spear #1, no images |
| 2 | Email bump | Reply in-thread with lowercase "thoughts?" |
| 2 | LinkedIn | Connect / InMail |
| 4–5 | Email | Venn diagram (touch 3) with the revenue-implications question |
| 7 | Call + SMS | Reference the earlier proof point |
| 10–12 | Video / DM | Produced Loom with cuts to the product UI |
| 14 | Email | New proof point or Challenger-style insight |
| 17 | Call + voicemail | Triple |
| 20 | Call + email | Break-up email (Cialdini courtesy/referral ask) |
Send manual nudges whenever a signal appears while the sequence runs.

## 6. Bumps and Nudges
- **Bump:** the author calls this the most effective email tactic. Reply to your own email with a lowercase "thoughts?" on day 2 of any sequence.
- **Nudge:** a manual ping sent while an automated sequence is still running (the author's own idea). Use it to react to signals or add a human touch.

## 7. Digital Pattern Interrupts
- Drop the pleasantry at the start.
- Write all lowercase.
- Drop the salutation.

## 8. Visual Prospecting
- The author claims visuals are processed vastly faster than text, so think like a product marketer and create striking imagery that converts.
- Never send images in the first email.
- **Venn diagrams:** simpler to build than they look. Overlap the capabilities that matter to the prospect (the book's example for a mobile-growth product overlaps attribution, deep linking, cost aggregation, push/in-app messaging, fraud, audience segmentation, audience targeting, trigger data, data enrichment). Send it on the 3rd touch and ask what the diagram implies for their revenue.

## 9. Video Prospecting
- Flat talking-head videos against a beige wall don't work. What matters is the visual, not the words.
- Produce lightly in Loom or iMovie, cutting from your face to software UIs, so it converts and stands out.
- Tailor the first seconds to the prospect. Send through WhatsApp, LinkedIn, Instagram or SMS DMs.

## 10. Handling Replies (SPIN and Challenger)
- Use SPIN (Situation, Problem, Implication, Need-Payoff) to dig into whatever the prospect says in a reply.
- Challenger: teach, tailor, take control, reframe their business with insight.
- Challenge executives to earn respect. Invite them to take one more look, or offer an unexpected result.
- For objections in comments or replies, use AVQ: Acknowledge, Value (a feature and benefit that counters the concern), Question (a CTA).

## 11. Cold Email Deliverability Checklist
- Set up DKIM, DMARC, SPF and DNS correctly.
- Warm slowly. Daily volume ramp: 10, 10, 20, 20, 50, 50, 100, 100, 100.
- Avoid spam trigger words (check a published spam-word list).
- Domain-warming tools named: Lemlist Lemwarm, Mailwarm, Reply.io, Mailshake, Warmbox.ai.
- 2024 update: Gmail and Yahoo require SPF, DKIM and DMARC alignment, one-click unsubscribe for bulk senders, and spam complaints under 0.3% (aim under 0.1%). Warm-up tools don't fix a bad list; relevance and small, accurate lists do. Open tracking is unreliable since Apple Mail Privacy Protection, so judge by replies and meetings. See `sequence-architecture-and-triggers.md` section 9.

## 12. Email Teardown Scorecard (apply the rules above)
| Criterion | Pass if |
|---|---|
| Subject | 1–3 words |
| Length | 3 sentences or fewer, under 50 words |
| Opener | No pleasantry or throat-clearing |
| Proof | Named direct competitor or close peer |
| Metric | Precise, non-round number and a named capability |
| Relevance | Ties to business priorities, not personal trivia |
| CTA | Soft, with tap-out; no hard time slots |
| Visuals | None in touch 1 |
| BS alarm | Reads naturally on mobile |
| Emotion | Pain/fear language or humor where it fits |
