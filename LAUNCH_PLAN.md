# InvoiceChaser — Launch Plan (draft, not yet published)

## The bet
Freelancers and small agencies lose time and money to late invoices, and most dread writing the follow-up email. Existing invoicing tools (FreshBooks, Wave, QuickBooks) bundle reminders into full accounting suites that are heavy and expensive for a solo freelancer who only wants to get paid. A focused, cheap tool for "who owes me and what do I send them" is a narrow niche with a clear pain point.

This is a hypothesis, not a guarantee. The plan below is built to test it cheaply before investing more.

## Phase 0 — Validate before anything else (week 1)
- [ ] Post in 3–5 communities where freelancers talk about payments (r/freelance, r/Entrepreneur, Indie Hackers, relevant Slack/Discord groups). Ask: "How do you chase late invoices?" Do not pitch yet.
- [ ] Collect 15+ replies. Look for the exact phrases people use. Reuse those words in the landing page.
- [ ] Set a go/no-go gate: at least 10 people say they'd pay ~$12/mo, or 5 say "I'll try it this week." If not, change the niche or the angle.

## Phase 1 — Soft launch (weeks 2–3)
- [ ] Deploy the static page (it is one file with no backend, so GitHub Pages, Netlify, or Cloudflare Pages all work). Choose a domain only after the name is validated.
- [ ] Add a simple waitlist or email capture, so you can follow up with people who signed up.
- [ ] Share in the same communities, plus one "build in public" post with a screenshot and the reminder-generator GIF.
- [ ] Target: 100 visits, 20 signups, 5 people who use it on a real invoice.

## Phase 2 — Monetization (weeks 3–6)
Free tier (the hook):
- Up to 5 open invoices
- Reminder drafts (all three stages)

Pro — $12/mo or $99/yr:
- Unlimited invoices
- Multi-client dashboard and CSV export
- Scheduled reminder emails (requires a backend and email sending, so build this only after validation)
- Custom templates with your own signature and tone

Rationale: freelancers already pay $10–30/mo for small tools, and a single recovered late invoice pays for a year. Price is a hypothesis; test $9, $12, and $19 with waitlist cohorts.

## Pricing and cost guardrails
- Hosting for the static MVP is free.
- Adding payments (Stripe) and scheduled email (Postmark/Resend) will create recurring costs. Do not add either until there are paying users or a clear waitlist demand.

## Channels, ranked by expected payoff per hour
1. Direct outreach to freelancers and small agencies who mention late payments in public posts (quality over volume).
2. Indie Hackers and "build in public" posts with real revenue numbers.
3. Product Hunt launch, only after 50+ active users and testimonials. Do not launch cold.
4. SEO pages for long-tail queries such as "how to write a late invoice reminder email." Each page should link to the tool.

## Draft copy

**Headline:** Get paid without writing the awkward email.

**Subhead:** Track every open invoice, see what's overdue, and send a polite, firm, or final reminder in one click.

**Three bullets:**
- See who owes you and how late they are, at a glance.
- Pick the right tone for each stage: friendly, firm, or final notice.
- Your data stays in your browser. No account required to start.

**Call to action:** Start tracking (free, no signup)

**Launch post draft (Indie Hackers / Reddit, after validation):**
> I kept putting off chasing late invoices because writing the follow-up email felt awkward. So I built a tiny tool: add an invoice, see how overdue it is, and copy a reminder that fits the stage. It's one HTML file, no account, and free for up to 5 open invoices. Would love feedback from anyone who freelances, especially on the email wording. What's the most common reason your clients pay late?

## Metrics to watch
- Waitlist signups per post (not total visits)
- % of signups who add at least one invoice (activation)
- % of free users who ask for more than 5 invoices (upgrade intent)
- Replies to the "how do you chase late invoices?" question (qualitative signal)

## What is NOT done yet (and needs your decision)
- No domain is registered.
- Nothing is deployed or posted anywhere.
- No payment processor, email service, or accounts are set up.
- Pricing is a hypothesis to test, not a confirmed number.
- The reminder templates are generic. Have someone who collects invoices for a living review them before launch.
