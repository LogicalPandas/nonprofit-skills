---
name: nonprofit-email-newsletter
description: "Plans a nonprofit's recurring e-newsletter (non-ask supporter updates): cadence, segment content strategy, template sections, content calendar, subject lines, and deliverability. Use when asked to \"design our monthly e-newsletter template,\" \"segment our newsletter list,\" \"improve our newsletter open rates,\" or \"should this go in the newsletter or the appeal email.\" Not for fundraising appeal emails (use nonprofit-annual-appeals), CRM or list tooling setup (use nonprofit-donor-crm), social content (use nonprofit-social-media), or donation page copy (use nonprofit-donation-page-copy)."
license: MIT
metadata:
  supervision: "unsupervised"
  supervision_note: "Recurring supporter updates, no ask and no filing."
  date_added: "2026-09-07"
  date_added_source: "git:1860ed47a83901ff5e6d45abc4a2ef05be8fd4cd"
  last_reviewed: "2026-12-30"
---

# Nonprofit Email Newsletter

## Boundaries

- **Newsletter vs. appeal test (apply every time):** if the email's primary CTA is "donate now," it
  belongs to `nonprofit-annual-appeals`, even when sent to the same list. A newsletter may carry only
  a soft, secondary giving mention (e.g., a small "support this work" link).
- Segmentation tooling and CRM/ESP setup: `nonprofit-donor-crm` (this skill defines what each
  segment should see).
- Social content: `nonprofit-social-media`. Donation page copy: `nonprofit-donation-page-copy`.

## Standard Deliverable: Newsletter Template Structure

A reliable recurring structure (readers learn to expect and scan it, improving engagement over time):

1. **Subject line + preview text** — see subject-line guidance below.
2. **Opening note** (2-4 sentences from the ED or a rotating staff voice) — sets the theme for this
   issue, not a generic "hello."
3. **Lead story** — one program update, milestone, or outcome, with a photo and a short pull-quote if
   available (source finished narratives from `nonprofit-storytelling` when featuring a beneficiary).
4. **Quick-hit updates section** — 2-4 short items (upcoming events, a new hire, a media mention, a
   volunteer need) as a scannable bulleted or card list, not full paragraphs.
5. **Spotlight** — rotate between volunteer, donor, staff, or partner spotlights issue to issue so no
   single audience type is neglected.
6. **Upcoming dates/CTA block** — event registrations, volunteer sign-ups; a small "ways to give"
   link, kept secondary in visual weight to informational content.
7. **Footer** — standard boilerplate (from `nonprofit-brand-messaging`), social links, the
   organization's valid physical postal address, and an unsubscribe link. A preference center is fine
   if it includes a "stop all" option and needs no login (see "Legal and mailbox-provider rules").

Worked issue outline (illustrative; replace with real program content):

```
Subject:   3 kids, 1 summer, 1 big win
Preview:   What happened when our reading camp doubled in size
Opening:   ED note (3 sentences) — theme: summer learning
Lead:      Camp recap + photo + one consented participant quote
Quick hits: • Fall volunteer orientation 9/12  • New program director  • Local radio mention
Spotlight: Volunteer — a tutor's first season (rotate to donor next issue)
Dates/CTA: Register for the open house (primary)  ·  Ways to give (small text link)
Footer:    Boilerplate · social links · postal address · unsubscribe from all / preferences
```

## Segmentation Strategy (Content Logic, Not Tooling)

Decide *what each segment should see*, then hand the technical list-building to `nonprofit-donor-crm`:

- **General subscribers** (signed up via website, no gift/volunteer history): broadest program-update
  content, low ask frequency, focus on building affinity before conversion.
- **Active donors:** can include slightly more outcome/ROI-of-your-gift framing ("here's what your
  support funded this quarter") without becoming a full appeal.
- **Volunteers:** prioritize volunteer opportunity content and volunteer spotlights; deprioritize
  financial asks, which can feel redundant to their time-based contribution.
- **Board/major stakeholders:** may warrant a distinct, higher-frequency or more detailed version
  (sometimes a separate "board update" is more appropriate than folding them into the general list).
- **Lapsed/inactive subscribers:** consider a distinct re-engagement newsletter track or sunset
  policy rather than lowering overall list deliverability by continuing to mail unengaged addresses.

## Subject Line and Deliverability Practices

- Default: keep subject lines under ~50 characters and specific ("3 kids, 1 summer, 1 big win" beats "Our
  July Newsletter"). Test subject lines on your own list and pick the winner by clicks.
- Avoid spam-trigger patterns (excessive punctuation/caps, "free," multiple dollar signs).
- Treat open rate as a rough signal. Apple Mail Privacy Protection loads tracking images whether or not
  the person opens the email, which inflates opens. Exclude Apple opens in the ESP report if it allows
  this, compare only periods counted the same way, and rely on clicks, replies, and sign-ups first.
- Maintain list hygiene: suppress hard bounces promptly and long-term inactive contacts periodically.
  Default for inactive: no clicks, replies, gifts, registrations, or volunteer activity in 12+ months;
  adjust against the org's own data. Do not suppress on opens alone: Apple Mail can make an inactive
  contact look active, and a reader who blocks images can look inactive. Send a "do you still want
  this?" message before suppressing. A bloated, unengaged list drags down sender reputation and can push
  future sends (including appeal emails) into spam folders for everyone.
- Send consistently on the same day/time pattern (e.g., first Thursday monthly) — consistency builds
  subscriber expectation.
- Always include a working unsubscribe link and honor opt-outs within 2 days. Ignored unsubscribes lead
  to spam complaints, which damage sender reputation.

## Legal and mailbox-provider rules

Checked December 30, 2026. Confirm current rules at the links before relying on them.

**CAN-SPAM (federal law).** The Act covers email whose primary purpose is advertising or promoting a
commercial product or service. A purely informational newsletter may fall outside it, but there is
[no blanket nonprofit exemption](https://www.govinfo.gov/content/pkg/FR-2008-05-21/html/E8-11394.htm):
an issue mainly promoting paid tickets, merchandise, or fee-based services can be covered. The FTC's own
enforcement power generally does not reach true nonprofits, but states and internet access providers can
sue them. Follow the rules on every issue so no one has to classify each send:

- Accurate "From" name and address, and a subject line that matches the content.
- A valid physical postal address (a registered PO box is allowed).
- A clear way to opt out of all marketing email, using only a reply or a single web page: no fee, and no
  information required beyond an email address.
- Opt-outs honored within 10 business days, and opted-out addresses never sold or shared.
- If the issue is mainly commercial, disclose clearly that it is an advertisement.

The [FTC compliance guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
lists penalties of up to $53,088 per email, unchanged for 2026. State law or non-U.S. subscribers can add
other rules; ask counsel if either applies.

**Gmail, Yahoo, and Outlook.com.** These are delivery conditions, separate from the law. Have whoever
manages the ESP and domain confirm:

| Check | Who requires it |
|---|---|
| SPF or DKIM on the sending domain | [Gmail](https://support.google.com/a/answer/81126) and [Yahoo](https://senders.yahooinc.com/best-practices/), all senders |
| SPF, DKIM, and DMARC (at least `p=none`), with the "From" domain aligned | Gmail and Yahoo bulk senders; [Outlook.com](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlook%E2%80%99s-new-requirements-for-high%E2%80%90volume-senders/4399730) for domains sending over 5,000 a day |
| One-click unsubscribe header, plus a visible link in the body | Gmail and Yahoo bulk senders (Yahoo also accepts a mail-to header) |
| Unsubscribes honored within 2 days (48 hours) | Yahoo bulk senders; Gmail ties delivery support to it |
| Spam complaints under 0.3%; aim for under 0.1% | Gmail and Yahoo set 0.3%; Gmail advises 0.1% |

- Gmail's bulk threshold is close to 5,000 messages to personal Gmail accounts in 24 hours, counted
  across the whole primary domain, so newsletters, appeals, and receipts add up. Reaching it once makes
  the domain a [bulk sender permanently](https://support.google.com/a/answer/14229414). Yahoo's page does
  not give a number.
- Meet the bulk rules even on a small list. Send from the organization's own domain, never from an
  @gmail.com address through an ESP.
- Check Gmail complaint rates in Google Postmaster Tools.

## Step-by-Step: Building or Running the Newsletter Program

1. Set cadence based on real content supply, not aspiration — a promised weekly newsletter with only
   monthly program updates worth sharing produces filler content and declining engagement; monthly or
   biweekly is realistic for most small-to-mid nonprofits.
2. Define the segment list and what differs per segment (per the strategy above); confirm the CRM/
   ESP can actually execute the planned segmentation before committing to it editorially.
3. Build the template structure once as a reusable layout; resist redesigning it every issue.
4. Maintain a rolling content calendar 4-8 weeks out, pulling from the same content pipeline as
   social media and the annual report so stories are captured once and reused across channels.
5. Draft using the org's messaging house voice; keep the CTA block visually secondary to information.
6. QA every issue: test links and the unsubscribe link, confirm the postal address appears, check
   personalization tags render correctly, and preview on mobile (many subscribers read on a phone).
7. Send, then review click rate, unsubscribe rate, and spam complaints by segment, with open rate as a
   rough secondary signal; watch for a rising unsubscribe rate as an early signal of ask-creep or
   declining relevance.
8. Periodically clean the list (bounce and long-term inactive suppression) on a set schedule (e.g.,
   twice yearly) rather than only reactively after a deliverability problem appears.

## Common Failure Modes

- **Ask creep:** the "newsletter" slowly becomes another appeal channel, fatiguing the list and
  blurring the metric picture for both channels — if this is happening, split into two distinct
  sends/tracks.
- **One-size-fits-all content** sent identically to donors, volunteers, and cold subscribers, missing
  relevance gains from minimal segmentation effort.
- **Irregular cadence** that trains subscribers not to expect (or open) the email.
- **No content pipeline coordination** with social/annual report teams, causing duplicated effort or,
  worse, stale content because "someone else already covered that story."
- **Ignoring list hygiene**, letting deliverability quietly degrade until even appeal emails
  (a much higher-stakes send) land in spam.
- **Overloading each issue** with too many CTAs (donate, volunteer, register, follow us, read this) —
  newsletters with a single primary CTA per issue outperform multi-ask emails on click-through.

## For advisors

- When a client says "our newsletter isn't working," first check whether it has quietly become an
  appeal channel (a strategy problem) before recommending template or subject-line fixes (tactical
  problems); the two need different recommendations.
