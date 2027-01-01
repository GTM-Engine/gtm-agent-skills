# Cold email sending setup

How to set up a domain for outbound email: SPF, DKIM, DMARC, one-click unsubscribe, and what Google, Yahoo and Microsoft currently ask of senders.

**Last checked against the linked sources: 29 December 2026.** Providers change these rules. If this guide and a provider's page disagree, the provider's page is right.

## What this guide will not tell you

Authentication proves who sent an email. It does not make the email wanted. Both big consumer mailbox providers advise against contacting people who did not ask:

- Google: do not send to people who did not sign up, and do not buy email addresses ([Google sender guidelines](https://support.google.com/mail/answer/81126)).
- Yahoo: send only to people who specifically requested it, and do not buy lists. Yahoo adds that unsolicited commercial email can harm your reputation ([Yahoo sender requirements](https://senders.yahooinc.com/best-practices/)).

If you send cold email anyway, a correct setup is the minimum. A small, relevant list matters more than anything in your DNS.

## The rules at a glance

| | Google (Gmail) | Yahoo | Microsoft (Outlook.com) |
| --- | --- | --- | --- |
| Applies to mail sent to | Personal Gmail accounts, not Google Workspace accounts | All domains and consumer brands hosted by Yahoo Mail, including AOL | outlook.com, hotmail.com and live.com |
| Bulk sender means | Close to 5,000 or more messages in 24 hours | "Significant volume". Yahoo gives no number | More than 5,000 emails per day |
| Every sender | SPF **or** DKIM, valid forward and reverse DNS, TLS, spam rate below 0.3% | SPF **or** DKIM, valid forward and reverse DNS, spam rate below 0.3% | Recommended to do the same as bulk senders |
| Bulk senders | SPF **and** DKIM **and** DMARC (at least `p=none`) | SPF **and** DKIM **and** DMARC (at least `p=none`) | SPF **and** DKIM **and** DMARC (at least `p=none`) |
| From: domain must match | SPF or DKIM domain | SPF or DKIM domain | SPF or DKIM domain, preferably both |
| One-click unsubscribe | Bulk senders, for marketing and promotional mail | Bulk senders, for marketing and promotional mail | Not required. A working, visible unsubscribe link is recommended |
| Source | [Guidelines](https://support.google.com/mail/answer/81126), [FAQ](https://support.google.com/mail/answer/14229414) | [Requirements](https://senders.yahooinc.com/best-practices/), [FAQ](https://senders.yahooinc.com/faqs/) | [Announcement](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlook%E2%80%99s-new-requirements-for-high%E2%80%90volume-senders/4399730) |

Three details that are often missed:

- **Subdomains count together at Google.** 2,500 messages from `example.com` plus 2,500 from `mail.example.com` in a day make you a bulk sender. The status is permanent once assigned ([FAQ](https://support.google.com/mail/answer/14229414)).
- **Google's guidelines do not cover mail to Workspace accounts.** Much business email goes to Workspace or Microsoft 365, where other filters and each company's own settings apply. Meeting the Gmail rules is a good baseline, not a guarantee.
- **Microsoft's announcement contradicts itself** about whether failing mail goes to Junk or is rejected. The later update in the post says rejected, with error `550 5.7.515`. Plan for rejection.

Set up everything in the bulk column even if you send little. It costs nothing extra.

## Setup

The examples use `example.com`. Replace it with your sending domain.

### 1. Choose the sending domain

Yahoo says that each IP address and each DKIM domain has its own reputation, and advises keeping bulk mail apart from user and transactional mail ([Yahoo](https://senders.yahooinc.com/best-practices/)). So avoid sending cold outreach from the same domain or subdomain as password resets and invoices.

Whichever domain you use, make it recognizably yours, put a real website on it, and make sure that someone reads the replies.

### 2. SPF

SPF lists the servers that may send for a domain. It is one TXT record on the domain used as the envelope sender, also called the return path or bounce address:

```text
example.com.   TXT   "v=spf1 include:_spf.google.com ~all"
```

This example is for Google Workspace. Your sending service tells you which `include` to use.

- **One SPF record per domain.** A domain must not have more than one ([RFC 7208, section 3.2](https://www.rfc-editor.org/rfc/rfc7208)). Combine services in one record.
- **At most 10 DNS lookups.** `include`, `a`, `mx`, `ptr`, `exists` and `redirect` count, including those nested inside an `include`. Going over returns a permanent error ([RFC 7208, section 4.6.4](https://www.rfc-editor.org/rfc/rfc7208)).
- **SPF checks the envelope domain, not the From: address people see.** Many sending services use their own envelope domain. SPF then passes for them and does nothing for your DMARC. Ask the service for a custom return path.

### 3. DKIM

DKIM signs each message. Your sending service creates the key pair and gives you a DNS record to publish. The name contains a selector, here `s1`:

```text
s1._domainkey.example.com.   TXT   "v=DKIM1; k=rsa; p=<public key>"
```

- Use a 2048-bit key. 1024 bits is the minimum for Gmail and Yahoo, and both recommend 2048 ([Google](https://support.google.com/mail/answer/81126), [Yahoo FAQ](https://senders.yahooinc.com/faqs/)). The standard says the same ([RFC 8301](https://www.rfc-editor.org/rfc/rfc8301)).
- Check that the signature uses **your** domain (`d=example.com`) and not the sending service's. Otherwise it does not help DMARC.
- Give every sending service its own selector, so that you can remove one without breaking the others.

### 4. DMARC

DMARC passes when SPF or DKIM passes **and** the passing domain matches the domain in the From: address. The match is called alignment. By default it is relaxed, so `mail.example.com` matches `example.com`.

Start by watching:

```text
_dmarc.example.com.   TXT   "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`rua` is where receivers send summary reports. If the address is on another domain, that domain must publish a record that allows it, or receivers must ignore the address ([RFC 9990](https://www.rfc-editor.org/rfc/rfc9990)). A DMARC reporting service normally does this for you.

Read the reports. Find every service that sends as your domain and fix those that fail. Then tighten the policy from `p=none` to `p=quarantine`, and to `p=reject` if it suits your domain. For domains whose users post to mailing lists, the standard advises against `p=reject`, and asks for at least a month on `p=none` and as long on `p=quarantine` first ([RFC 9989](https://www.rfc-editor.org/rfc/rfc9989)).

**The DMARC standard changed in May 2026.** [RFC 9989](https://www.rfc-editor.org/rfc/rfc9989) replaced RFC 7489. In practice:

- Records still start with `v=DMARC1`, and receivers ignore tags they do not know, so an old record does not break.
- The `pct` tag was removed. Older guides use `pct=25` for a gradual rollout, and [Google's setup page](https://knowledge.workspace.google.com/admin/security/set-up-dmarc) still described `pct` when this was checked. Do not build a new rollout on it.
- The new `t=y` tag marks a policy as being tested. Receivers are asked to apply one level less: `quarantine` is treated as `none`, and `reject` as `quarantine`.
- The new `np` tag sets a policy for subdomains that do not exist.

### 5. One-click unsubscribe

An unsubscribe link in the email body is not enough for Google or Yahoo. The message needs two headers, defined in [RFC 8058](https://www.rfc-editor.org/rfc/rfc8058):

```text
List-Unsubscribe: <https://example.com/unsubscribe/unique-id>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

- The address must be HTTPS, must accept a POST request, and must not answer with a redirect.
- It must work without a login, a cookie or a second question. The unique ID has to identify the person and the list.
- The DKIM signature must cover both headers.
- A `mailto:` link alone does not meet Google's requirement ([FAQ](https://support.google.com/mail/answer/14229414)).

Google requires this for marketing and promotional mail, and says that recipients, not Google, decide what a message is. A cold sales email is safest treated as promotional.

How fast an opt-out must be honored:

| Source | Limit |
| --- | --- |
| [Google](https://support.google.com/mail/answer/14229414) | 48 hours |
| [Yahoo](https://senders.yahooinc.com/faqs/) | 2 days |
| [US CAN-SPAM Act](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business) | 10 business days |

Work to the shortest. Better still, remove the person at once, from every campaign and every sending tool, not only the one they answered.

### 6. Server details

If you use Google Workspace, Microsoft 365 or an established sending service, they normally handle these. If you run your own server, check that:

- the sending IP has a PTR record, and that hostname resolves back to the same IP
- connections use TLS
- each message has one From: address and a valid `Message-ID`

### 7. Test before the first send

Look up the TXT records with any online DNS lookup tool. Check these three names, with your own domain and DKIM selector:

- `example.com` for SPF
- `s1._domainkey.example.com` for DKIM
- `_dmarc.example.com` for DMARC

Then send a message to a personal Gmail account you own, through the real sending tool. Open it, choose **Show original**, and check that SPF, DKIM and DMARC all say `PASS`, and that the DKIM domain is yours. Test every sending tool separately.

## Increasing volume

Google advises starting low, sending at a steady rate, avoiding bursts, and increasing slowly while watching errors and spam rate. It warns that suddenly doubling volume can cause rate limits or harm reputation ([Google](https://support.google.com/mail/answer/81126)).

None of the provider pages linked here gives a safe number of cold emails per mailbox per day, or a number of warm-up days. Figures such as "30 a day" or "two to four weeks" are conventions among sending vendors, including GTM Engine, which maintains this guide. Treat them as cautious starting points, not rules.

## Watch these numbers

| Number | Where | Act when |
| --- | --- | --- |
| Gmail spam rate | [Google Postmaster Tools](https://postmaster.google.com) | It passes 0.1%. Never let it reach 0.3% |
| Yahoo complaints | [Complaint Feedback Loop](https://senders.yahooinc.com/complaint-feedback-loop/) | It nears 0.3% |
| Hard bounces | Your sending tool | They rise. Remove each address at once and check where the list came from |
| SMTP errors | Your sending tool | Any `4.7.x` or `5.7.x` code appears. [Google](https://support.google.com/mail/answer/14229414) and [Yahoo](https://senders.yahooinc.com/smtp-error-codes/) explain theirs |
| Replies and opt-outs | Your sending tool | Opt-outs exceed interested replies |

0.1% is 1 complaint in 1,000 emails, and 0.3% is 3 in 1,000. Yahoo counts only mail delivered to the inbox, so a rate calculated from everything you sent looks better than the one Yahoo sees.

Do not use open rate to judge delivery. Google says it does not track open rates, cannot verify those reported by others, and that low open rates are not necessarily a sign of delivery problems ([Google](https://support.google.com/mail/answer/81126)).

## The law

This is a starting point, not legal advice. The recipient's country matters as well as yours.

- **United States.** The CAN-SPAM Act has no exception for business-to-business email. Commercial email needs accurate headers and subject lines, identification as an ad, a valid postal address, and an opt-out that keeps working for at least 30 days after sending ([FTC guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business), [15 U.S.C. 7704](https://www.law.cornell.edu/uscode/text/15/7704)).
- **European Union.** Article 13 of the ePrivacy Directive requires prior consent for direct marketing email to natural persons, with a limited exception for existing customers. For other subscribers, such as companies, it leaves protection to each member state, so rules differ ([consolidated text](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219)). The GDPR also applies to named business contacts, because their details are personal data ([GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)).
- **United Kingdom.** The consent rule in regulation 22 of PECR covers "individual subscribers" ([regulation 22](https://www.legislation.gov.uk/uksi/2003/2426/regulation/22)). A company is a "corporate subscriber" under [regulation 2](https://www.legislation.gov.uk/uksi/2003/2426/regulation/2). Data protection law still applies to named people.
- **Everywhere else.** Check before sending. Do not assume that the US rules apply.

## Checklist

- [ ] Cold outreach is kept apart from transactional email
- [ ] One SPF record, 10 lookups or fewer
- [ ] DKIM signs with your own domain and a 2048-bit key
- [ ] DMARC is published, and someone reads the reports
- [ ] A test message shows `PASS` for SPF, DKIM and DMARC from every tool
- [ ] Both one-click unsubscribe headers are present, and the link works
- [ ] Opt-outs apply across every tool within 48 hours
- [ ] Postal address is in the email
- [ ] The rules for each recipient country were checked
- [ ] Someone is responsible for checking the spam rate every week

## Sources

All opened on 29 December 2026.

- Google: [Email sender guidelines](https://support.google.com/mail/answer/81126), [Sender guidelines FAQ](https://support.google.com/mail/answer/14229414), [Set up DMARC](https://knowledge.workspace.google.com/admin/security/set-up-dmarc)
- Yahoo: [Sender requirements and recommendations](https://senders.yahooinc.com/best-practices/), [FAQs](https://senders.yahooinc.com/faqs/)
- Microsoft: [Outlook's requirements for high-volume senders](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlook%E2%80%99s-new-requirements-for-high%E2%80%90volume-senders/4399730)
- IETF: [RFC 7208 (SPF)](https://www.rfc-editor.org/rfc/rfc7208), [RFC 6376 (DKIM)](https://www.rfc-editor.org/rfc/rfc6376), [RFC 8301 (DKIM keys)](https://www.rfc-editor.org/rfc/rfc8301), [RFC 9989 (DMARC)](https://www.rfc-editor.org/rfc/rfc9989), [RFC 9990 (DMARC reports)](https://www.rfc-editor.org/rfc/rfc9990), [RFC 8058 (one-click unsubscribe)](https://www.rfc-editor.org/rfc/rfc8058)
- Law: [FTC CAN-SPAM guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business), [15 U.S.C. 7704](https://www.law.cornell.edu/uscode/text/15/7704), [ePrivacy Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219), [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [PECR regulation 2](https://www.legislation.gov.uk/uksi/2003/2426/regulation/2), [PECR regulation 22](https://www.legislation.gov.uk/uksi/2003/2426/regulation/22)
