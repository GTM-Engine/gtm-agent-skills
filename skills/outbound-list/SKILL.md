---
name: outbound-list
description: Build a list of companies and people for outbound sales that leaves out current customers, open deals, competitors and anyone who opted out. Use when someone asks for a prospect list, a target account list, a list for a campaign, or asks to check a list against the CRM before outreach.
license: MIT
---

# Outbound list that excludes customers and open deals

A good list is defined as much by who is left out as by who is on it. Emailing a customer a cold pitch, or someone in the middle of a deal, costs more than a missing prospect. This skill builds the exclusions first and shows a reason for every company it removes.

## What you need

- **The target:** industry, company size, location, and the roles to reach. If the person has no written profile, ask for three of their best customers and draft one from what those have in common. Confirm it before searching.
- **The exclusion sources:** current customers, open deals, and the opt-out list. Ask for all three. If one is unavailable, say plainly that the list has not been checked against it. **Without the opt-out list, nothing is ready to use:** in the output, rename "Ready to use" to "Passed the checks so far", in the summary and in the table heading.
- **A source of companies:** a data provider, a directory, an event list, or web research.

**Only checking an existing list?** Skip steps 1 and 4, and do not add people in step 7. If there is no target profile, skip step 6 as well and write "fit not checked". The exclusion steps always apply, including the opt-out check by email address.

Spreadsheet columns that work for every list: `company`, `domain`, `status`, `reason`, `source`, `source_date`.

## Steps

1. **Write the target down** as rules that can be checked, such as "software companies, 50 to 500 employees, headquartered in the US". Replace words like "innovative" with something you can look up.
2. **Build the exclusion list before the target list.** Include:

   | Group | Why |
   | --- | --- |
   | Current customers, and their parents and subsidiaries | They should hear from their account team |
   | Open deals | A cold email undercuts the person working the deal |
   | Opted out, unsubscribed, or asked not to be contacted | Required by law in many countries, and by basic respect |
   | Hard bounced addresses | The address does not work |
   | Competitors, partners, investors, vendors | Not prospects |
   | Recently lost deals and recent campaign recipients | Ask how long to wait. Until you have an answer, put anything from the last 90 days under "Needs your decision" |

3. **Normalize both lists before comparing.** Lowercase the domain. Remove `https://`, `www.`, paths and trailing slashes. Compare domains, not names: "Acme", "Acme Inc." and "ACME Holdings" may or may not be the same company.
4. **Find candidates.** Record where each came from and when. Estimate the count first, and narrow the target if it is far larger than the team can work.
5. **Remove exclusions in two passes.** First, exact domain matches. Second, near matches: same or partly the same name with a different domain ("Tern Robotics" and "Tern Holdings"), a country domain such as `example.co.uk`, a known parent or subsidiary, or an email domain that differs from the website. Put near matches in a review list. Do not decide them silently.
6. **Check fit.** Open the website of each remaining company, or of a random sample of 20 if the list is long. Report how many of the sample fit. If fewer than 80% fit, fix the target rules and start again from step 4.
7. **Add people last.** Choose the roles that own the problem, usually one to three people per company. Check every person, including those already on the list, against the opt-out list by email address. Do not guess email addresses from a pattern and present them as verified.
8. **Report the numbers**, then hand over the list.

### Doing the match in a spreadsheet

Clean both lists as in step 3 first. This formula does not remove `https://`, `www.` or paths. With candidate domains in column B, and exclusions on a sheet named `Exclude` with the domain in column A and the reason in column B:

```text
=IFERROR(VLOOKUP(LOWER(TRIM(B2)), Exclude!A:B, 2, FALSE), "keep")
```

This only finds exact matches, so the near-match pass still has to be done.

## Output

```markdown
## Summary
- Candidates found: <n> (source, date)
- Removed: <n> customers, <n> open deals, <n> opted out, <n> other (say which)
- Needs your decision: <n>
- Ready to use: <n>
- Not checked against: <any group from step 2 with no data>

Every company is in exactly one of the three tables below.

## Needs your decision
| Company | Domain | Looks like | Why it is unclear |

## Ready to use
| Company | Domain | Why it fits | Contact | Role | Source | Date |

## Removed
| Company | Domain | Reason |
```

## Rules

- Show removed companies with reasons. A list that hides its exclusions cannot be checked.
- When unsure whether a company is a customer, leave it out and ask.
- Contact details are personal data. Collect only what the outreach needs, and keep the source so you can answer "where did you get my details?".
- Do not collect data from a site whose terms forbid it.
- Building a list is not permission to contact it. Do not enroll or email anyone from this skill.
- Check exclusions again on the day of sending. Deals open and people opt out after a list is built.

## Optional: with the GTM Engine MCP server

Skip this section if you use another CRM.

| Step | Tool | Changes data or costs credits? |
| --- | --- | --- |
| Read saved customer profiles | `gtm_list_products` | No |
| Customers | `gtm_search_accounts`, filter `relationship_type` equals `customer` | No |
| Open deals | `gtm_search_accounts`, filter `sales_status` equals `pipeline`; cross-check with `gtm_search_opportunities` and `gtm_list_stages` | No |
| Exact filter values | `gtm_list_prospect_filter_values` | No |
| Credit balance and prices | `gtm_get_credits` | No |
| Count matches | `gtm_search_prospect_accounts` with `estimate_only: true` | No |
| Find companies | `gtm_search_prospect_accounts` | Uses credits |
| Find people | `gtm_search_prospect_contacts` | Uses credits |
| Save the list | `gtm_import_prospect_accounts`, `gtm_import_prospect_contacts` | Dry run without `confirm: true`. With it, creates records and uses credits |
| Import progress | `gtm_get_prospect_import` | No |
| Look up work emails | `gtm_find_contact_info` | Dry run without `confirm: true`. With it, uses credits |

- Prospect search already leaves out records that are in GTM Engine and reports how many in `excluded_count`. It cannot know about customers that are missing from the CRM or stored under another domain, so keep the near-match pass.
- Pass `query` to the search tools only when needed: it uses credits on every call. `filters` does not.
- If a CRM is connected, imported records are normally created there too. Say so before importing.
- Show the dry run, including the credit cost, and wait for a yes before calling a tool with `confirm: true`.
