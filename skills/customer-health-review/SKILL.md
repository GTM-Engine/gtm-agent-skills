---
name: customer-health-review
description: Review the health of one customer or a whole customer list, with evidence for each rating, and pick the few accounts that need action now. Use for renewal planning, churn risk reviews, quarterly customer reviews, or when someone asks which customers are at risk.
license: MIT
---

# Customer health review

Decide which customers need attention this week, and why. The value is in the evidence and the next action, not in the score.

## What you need

- A list of customers with renewal date and annual value.
- As many of these as you can get: product usage, support tickets, call notes, emails, payment status, main contacts.
- The date of the review. Every "recent" is measured from it.

Useful spreadsheet columns: `company`, `domain`, `annual_value`, `renewal_date`, `owner`, `main_contact`, `last_two_way_contact`, `usage_now`, `usage_90_days_ago`, `open_tickets`, `oldest_ticket_date`, `overdue_invoice`.

## Steps

1. **Fix the scope.** Which customers, which date, and who counts as a customer. Leave out churned accounts. Keep accounts that dropped one product but still pay for another.
2. **Gather evidence for five signals.** Record a date for each.

   | Signal | Healthy | Worrying |
   | --- | --- | --- |
   | Use | Steady or rising against their own past | Falling by a third or more in 90 days, or key users stopped |
   | Contact | A two-way conversation in the last 45 days | Only our messages, no replies |
   | People | An active sponsor and at least one other contact | The sponsor left, or we know only one person |
   | Results | They have named a result they got | Nobody can say what they got from it |
   | Friction | Problems are solved and they agree | An old open problem, an overdue invoice, talk of alternatives |

   These limits are starting points. Replace them with your own once you have looked back at what past churned customers did.

3. **Rate each signal** good, worrying or unknown. **Unknown is not good.** An account with no data is a finding in itself.
4. **Rate the account:**
   - **At risk:** the customer said they may leave, or the sponsor left with no replacement, or three or more signals are worrying.
   - **Watch:** one or two signals are worrying, or two or more are unknown.
   - **Healthy:** at least four signals are good and none is worrying.

   If an account fits more than one rating, use the worst.
5. **Order by urgency,** not by score: first at-risk accounts by renewal date, then by annual value. A medium risk that renews in 30 days comes before a high risk that renews in 11 months, unless the customer has said they are leaving.
6. **Choose one next action per account** that needs one: who does what by when. "Check in" is not an action. "Ask Priya whether the March export problem still blocks the finance team" is.
7. **Look across accounts.** If several share a cause, such as the same missing feature, say so once at the top.

## Output

```markdown
# Customer health review, <date>

**Summary:** <n> customers reviewed. <n> at risk (<total annual value>), <n> watch, <n> healthy.
**Shared causes:** <only if real>
**Missing data:** <sources that were not available>

## Act now
### <Customer> - renews <date>, <annual value>
- Rating: At risk
- Evidence: <signal> - <fact> (<source, date>)
- Against this: <evidence that points the other way>
- Next action: <who, what, by when>

## All accounts
| Customer | Renewal | Value | Use | Contact | People | Results | Friction | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

## Rules

- Show the evidence next to every rating. If there is none, the rating is a guess, and must say so.
- Look for evidence against your own rating before you finish.
- Compare a customer's use with their own past, not with bigger customers. Allow for seasons and holidays.
- One angry ticket is not churn, and one friendly call is not health.
- Do not state a churn probability in percent unless it comes from a model tested on past data.
- Keep internal ratings out of anything the customer may see.
- This skill only reads and recommends. Ask before changing records or contacting customers.

## Optional: with the GTM Engine MCP server

Skip this section if you use another CRM.

| Step | Tool | Changes data or costs credits? |
| --- | --- | --- |
| List customers | `gtm_search_accounts`, filter `relationship_type` `eq` `customer` and `sales_status` `not_in_or_null` `["churned"]`, so customers with no status are kept | No |
| Value and renewal date | `gtm_get_account` (`arr`, `renewal_date`) | No |
| Recent contact | `gtm_list_activities` with `account_id` and `after` | No |
| What was said | `gtm_get_activity`, `gtm_get_activity_transcript` | No |
| Main contacts | `gtm_search_contacts` | No |
| Renewal and upsell deals | `gtm_list_opportunities` with `account_id` | No |
| Usage or other custom fields | `gtm_list_fields` to find the keys | No |
| GTM Engine's own health score | `gtm_test_account_health` with `account_id` | Runs a score if there is none. A free workspace includes one |
| Save an agreed note or field | `gtm_create_activity`, `gtm_update_account` | Yes |

- `gtm_test_account_health` returns a score from 1 to 100 with reasons. Use it as one more source. If it disagrees with your rating, show both and explain the difference.
- Product usage and support tickets appear only if the team sends them to GTM Engine. If they are missing, rate those signals unknown.
- `gtm_create_activity` attaches to contacts or opportunities, not directly to an account.
