---
name: cold-campaign-review
description: Draft a short cold email sequence, or review an existing one, for accuracy, relevance, length, opt-out and sending readiness. Use when someone asks to write cold emails, draft an outbound sequence, or check a campaign before it goes live. Never contacts prospects or activates a campaign.
license: MIT
---

# Cold campaign draft and review

Draft a sequence a busy stranger would not resent, then review it as a skeptic. The result is always a draft. A person decides whether to send it.

## What you need

- Who it is for: role, type of company, and why now.
- What is offered, in one plain sentence.
- Proof that can be shown: a customer who agreed to be named, a published number, a public demo.
- Who it is from, their real reply address, and the company's postal address.
- For a review: the full text of every step, the delays, and the sending setup.

If there is no proof, write without it. Do not invent customers, numbers or results.

If something else is missing, draft anyway. Put a placeholder such as `[postal address]` in the text, and list it under "Must fix". Do not guess how the product works.

## Part 1: Draft

1. **Name one problem** that this role has and this offer solves. If you need the word "and", choose one.
2. **Find the reason for writing to this person.** Something true and checkable about the company or role. If nothing specific is known, be honest and general. A fake compliment is worse than none.
3. **Write email 1** in this order: why I am writing to you, the problem, what we do about it, one easy question. Aim for 50 to 120 words in plain text.
4. **Write one or two follow-ups.** Each must add something: a different angle, an example, a useful link. "Just bumping this" adds nothing.
5. **Set delays** of at least three days between steps. Stop on any reply, not only a positive one.
6. **Make opting out easy.** Every step carries a clear way to say no and the postal address.

### Subject lines

Describe the email, in the words the reader would use. Do not start with `Re:` or `Fwd:` unless it is a real reply or forward. Google's sender guidelines name this as misleading. A follow-up sent in the same thread as your own earlier email may carry `Re:`, because that thread exists. For each step, say whether it starts a new thread or continues one.

### Variables

For every variable, write down what happens when it is empty. `Hi {{first_name}},` turns into `Hi ,` for a contact with no first name. Give a fallback, or leave the contact out. Each sending tool has its own way of writing fallbacks, so list them in the output and do not make up the syntax.

## Part 2: Review

Go through every check, including on your own draft. Quote the text that fails and offer a rewrite. **If you were not told, the check fails:** write "not provided". Any failed check goes under "Must fix", and the verdict is then "needs changes".

| Check | Fails when |
| --- | --- |
| True | A result or number has no source, or a customer is named without permission. What the product does can rest on the sender's description. What it achieves, such as time or money saved, needs evidence |
| Specific | The email would make sense to someone in a different role, or it pretends to know the company. An honest opening based on the role passes; note it under "Worth improving" |
| One ask | There are two questions, or a question and a calendar link |
| Honest subject | The subject hides that this is a first contact |
| Length | Email 1 is over 120 words, or a follow-up is over 80 |
| Variables | A variable has no fallback, or does not exist in the data |
| Follow-ups | A step repeats an earlier one or adds nothing |
| Timing | Steps are less than three days apart, or a reply does not stop the sequence |
| Opt-out | A step has no clear way to say no, or no postal address |
| Legal | A point in the legal check below is not met, or a country has not been checked |
| Audience | The list was not checked against customers, open deals and opt-outs |
| Sending setup | SPF, DKIM or DMARC is missing or untested, or replies go to an unread inbox |

The word limits count the body, without greeting and footer. The limits on words and days are working defaults from this skill, not provider rules. Adjust them to your own reply data.

Then read the sequence once as the recipient: "Would I understand in five seconds why this came to me?" If not, rewrite the opening.

### Legal check

Rules depend on where the recipient is, and some countries need consent before the first email. This is not legal advice. At minimum:

- **United States:** the CAN-SPAM Act covers business email too. It requires accurate headers and subject lines, identification as an ad, a postal address, and opt-outs honored within 10 business days. See the [FTC guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business).
- **European Union:** marketing email to individuals needs prior consent. For email to companies, each member state sets its own rules. See Article 13 of the [ePrivacy Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219).
- **Every other country:** ask which countries are on the list. Hold back the contacts in every country outside the United States, EU members included, until someone has confirmed that the email is allowed there. If the countries are unknown, hold back everyone.

## Output

```markdown
## Verdict: <ready for a person to approve | needs changes>

## Must fix
1. <check>: "<quoted text>" -> <rewrite>
2. <check>: not provided -> <what is needed>

## Worth improving
- ...

## Sequence
<the full text with your rewrites applied>

### Step 1 (day 0, new thread)
Subject: ...
<body>

### Step 2 (day <n>, new thread or same thread)
...

## Before sending
- Audience: <who, how many, excluded groups, date last checked>
- Variables and fallbacks: ...
- Claims and where each comes from: ...
- Countries on the list, and which are held back: ...
```

## Rules

- Never send, schedule, activate or enroll. Return a draft and stop, even if the campaign looks ready.
- Do not imply a relationship, a referral or an earlier conversation that did not happen.
- Do not write text meant to avoid spam filters, such as odd spelling or hidden content.
- Judge results by replies, positive replies, bounces, spam complaints and opt-outs. Treat open rates with caution: Google says it cannot verify open rates reported by third parties.

## Optional: with the GTM Engine MCP server

Skip this section if you use another sending tool.

**Draft**

| Step | Tool |
| --- | --- |
| Check which inboxes may send | `gtm_list_campaign_sending_inboxes` with `campaign_type: cold_outbound` |
| Read what worked before | `gtm_list_campaigns`, then `gtm_list_campaign_performance` and `gtm_get_campaign_performance` |
| Create the draft with its steps | `gtm_create_campaign` with `status: draft` and `campaign_type: cold_outbound` |

**Review**

| Step | Tool |
| --- | --- |
| Read a campaign and its steps | `gtm_get_campaign`; if `builder_managed` is true, use `gtm_get_campaign_sequence` |
| Rewrite a step | `gtm_update_campaign_step`, or `gtm_set_campaign_sequence_steps` for a builder campaign |
| See a real rendered email | `gtm_send_campaign_step_test` |

- `include_unsubscribe_link` is on by default for marketing campaign types, and cold outbound is not one of them. Set it to `true` yourself.
- `gtm_send_campaign_step_test` sends a real email to the signed-in user, not to the contact, and counts toward the inbox's daily limit. Ask first.
- `gtm_set_campaign_sequence_steps` replaces the whole step list. Read the current steps first, and pass back every step you want to keep.
- `gtm_update_campaign_step` on an active campaign changes emails that have not been sent yet. Pause and ask before editing a live campaign.
- Do not call `gtm_update_campaign` with `status: active`, `gtm_publish_campaign_sequence`, `gtm_enroll_campaign_contacts` or `gtm_enroll_campaign_accounts` from this skill. Those make outreach go live.
