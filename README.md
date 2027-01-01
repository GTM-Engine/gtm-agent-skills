# GTM agent skills for Claude Code, Codex and other AI assistants

Sales and customer success skills for AI assistants, and plain guides for people. They cover everyday go-to-market (GTM) work: preparing for calls, building prospect lists, reviewing cold email, updating the CRM and checking customer health.

Every skill works with any CRM, or with a spreadsheet. No account with any vendor is needed.

> **Who maintains this:** [GTM Engine](https://www.gtmengine.ai), a company that sells sales software. The maintainer is Robert Moseley. Each skill ends with an optional section for users of the GTM Engine MCP server. You can ignore or delete that section, and the rest works the same. The guides are vendor-neutral and link to primary sources.

## Skills

| Skill | Use it to | What it changes |
| --- | --- | --- |
| [account-brief](skills/account-brief) | Prepare a one-page brief before a call | Nothing. It only reads |
| [outbound-list](skills/outbound-list) | Build a prospect list without customers, open deals or opt-outs | Saves a list only if you approve |
| [cold-campaign-review](skills/cold-campaign-review) | Draft a cold email sequence, or review one | Creates or edits drafts. Never sends to prospects |
| [post-call-crm-update](skills/post-call-crm-update) | Turn a transcript or notes into CRM updates | Writes only what you approve |
| [customer-health-review](skills/customer-health-review) | Find the customers that need attention, with evidence | Nothing, unless you ask it to save a note |

## Guides

Both are in the [guides folder](guides).

| Guide | Covers |
| --- | --- |
| Cold email sending setup | SPF, DKIM, DMARC, one-click unsubscribe, and the Google, Yahoo and Microsoft sender rules |
| CRM data hygiene for AI agents | Record keys, retries, field rules, approvals, and rules to copy into your agent |

## Use a skill

Each skill is one folder of plain text instructions in the open [Agent Skills format](https://agentskills.io/specification).

- **As a Claude plugin:** adds all five skills and the GTM Engine connector together. The skills work without the connector, so leave it signed out if you don't use GTM Engine.
- **One skill in Claude on the web or desktop:** compress the skill's folder as a ZIP file and upload it. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
- **Claude Code:** copy the skill's folder into your skills folder. See the [Claude Code skills guide](https://code.claude.com/docs/en/skills).
- **Codex:** see the [Codex skills guide](https://developers.openai.com/codex/skills).
- **Several assistants at once:** the open source [skills tool](https://github.com/vercel-labs/skills) can add these skills if you give it this repository's name, GTM-Engine/gtm-agent-skills. It collects anonymous usage data.
- **Any other assistant:** open the skill's folder and paste its text into the chat or into the assistant's instructions.

Then ask in your own words:

> I have a call with Acme at 3pm. Prepare a brief. Here is our CRM spreadsheet.

> Here are my notes from today's call. What should change in the CRM?

> Review this email sequence before we send it.

The assistant can only use what you give it. Attach a file, paste text, or connect your CRM.

## Optional: connect the GTM Engine MCP server

If you use GTM Engine, the skills can read and update your workspace directly. The server is hosted at [api.gtmengine.ai/v1/mcp](https://api.gtmengine.ai/v1/mcp), and you sign in through your browser. The Claude plugin already includes it. For Claude Code, Codex, ChatGPT, Cursor, VS Code and others, follow the [setup guide](https://docs.gtmengine.ai/docs/mcp/install).

Good to know:

- The assistant acts as you, with your role and permissions in GTM Engine. You may not see every tool named in a skill.
- Some tools change real data, can sync to a connected CRM, or use paid credits. The skills say which. Keep your assistant's approval prompts on.
- Details: [overview](https://docs.gtmengine.ai/docs/mcp), [tool reference](https://docs.gtmengine.ai/docs/mcp/tools), [permissions and security](https://docs.gtmengine.ai/docs/mcp/permissions).

## What the connector can do in your name

The five skills never contact prospects or publish anything. One of them can send you a test email, and asks first. The GTM Engine connector has more tools than the skills use. Once you sign in, and if your GTM Engine role allows it, the assistant can:

- **Send:** turn on campaigns, enroll contacts and approve campaign steps, which sends real emails and LinkedIn messages. It can also send test emails, run workflows that send emails or Slack messages, and send product feedback to GTM Engine.
- **Publish:** post approved content to your website, LinkedIn or X, now or on a schedule. It can also give a private image or video a public link.
- **Delete:** permanently delete workflows, agents, triggers, webhook endpoints, campaign steps and campaign series. It has no tool that deletes accounts, contacts or deals.
- **Change records:** create and update accounts, contacts, deals, activities, fields and pipelines. Changes can sync to your connected CRM.
- **Spend credits:** prospect searches, imports, enrichment, scoring, contact lookups and some AI features use your organization's credits. It has no tool that makes a payment or buys credits.
- **Change connections and access:** start connecting a CRM, mailbox or call recorder, which you finish in your browser. It can also send workspace events to a web address you choose, and replace webhook secrets. It has no tool that invites people or changes their roles.

Keep your assistant's approval prompts on, and read each action before you approve it. The [tool reference](https://docs.gtmengine.ai/docs/mcp/tools) lists every tool.

## How opt-outs are handled

People you contact through a GTM Engine campaign can stop the messages, and unsubscribed contacts are skipped:

- **One unsubscribe covers every campaign.** When someone unsubscribes, GTM Engine stops every campaign they are in across your workspace, not only the one they answered. It also covers other contacts with the same email address.
- **Checked twice.** GTM Engine checks for opt-outs when a contact is enrolled and again right before each message is sent.
- **Unsubscribe link:** it is on by default for new campaigns, including cold outreach. You can turn it off, but keep it on for anyone who did not ask to hear from you. Campaigns created before this default keep their own setting, so check them.
- **Replies:** a reply that asks you to stop, by email or LinkedIn, counts as an opt-out. By default, any other reply stops only that campaign for that person. An out-of-office reply pauses it until they are back.
- **Requests from elsewhere:** if someone asks you to stop by phone or in person, record it in your CRM, remove them from active campaigns and leave them out of your lists. The outbound-list skill checks new lists against your opt-outs.
- **What this does not cover:** one-off emails and emails sent by a workflow's Send Email step do not check opt-outs, so check those people yourself. If you send through Instantly, stop anyone already added to a campaign there in Instantly too.

You are responsible for honoring every opt-out.

## Business contact data

Through the connector, GTM Engine can return business contact details for people who did not sign up for it.

- **Where it comes from:** your own CRM, email, calendar and calls. Prospect search, enrichment and contact lookup also use Ocean.io (people and companies), Waterfall.io (work email and phone), and Reverse Contact and Enrich Layer (professional profiles). Workflows and agents can also search the public web.
- **Why GTM Engine may hold it:** legitimate interests under GDPR Article 6(1)(f), to help businesses reach people about their professional roles.
- **How to be removed:** if your details are listed, email [compliance@gtmengine.ai](mailto:compliance@gtmengine.ai) with your name, work email and LinkedIn profile link. It's free and needs no account. GTM Engine will delete the copies it can trace to these providers, ask the providers to remove you, and tell any customer still holding your details.

## Data

The skills are text instructions. They contain no code and collect nothing.

- **Without the connector,** the skills use only what you give the assistant, such as files, notes, other connectors and public web pages.
- **With the connector,** the assistant reads and writes your GTM Engine workspace through api.gtmengine.ai. What you ask it to look up or save is sent there. That can include names, work emails, deal details and call notes. See the [privacy policy](https://www.gtmengine.ai/trust-center/privacy-policy).

## Before you rely on this

- Assistants make mistakes. Check names, numbers and dates before you act on them.
- Customer data goes to the assistant you use. Make sure that your company allows it.
- Nothing here is legal advice.
- Limits in the skills, such as "no contact in 45 days", are starting points unless a source is linked.

## Get help

For the connector or your GTM Engine account, email [support@gtmengine.ai](mailto:support@gtmengine.ai). For a mistake in a skill or guide, open an issue in this repository. If tools are missing after you sign in, ask your GTM Engine admin to check your role, then start a new chat.

## Contributing

Corrections are the most useful contribution, above all where a guide is out of date. The maintainer rechecks the cold email guide against its sources every three months, and the date at the top shows the last check. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
