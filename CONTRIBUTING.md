# Contributing

Thank you for helping. Corrections, clearer wording and new skills are all welcome.

This repository is maintained by Robert Moseley at GTM Engine, a software company. Contributions are judged on whether they help someone who does not use GTM Engine. Improvements that mention other tools are welcome on the same terms.

## Report a mistake

Open an issue with the file, the sentence, and a link to a source that shows the correct information. For sender rules and laws, link to the provider, the standard or the law itself, not to a blog post about it.

## Propose a change

1. For a new skill or guide, open an issue first and describe the job it does. This avoids wasted work.
2. Keep each pull request to one subject.
3. Say how you tested it: which assistant, what input, and what happened.

## Rules for skills

- One folder per skill in `skills/`, with a `SKILL.md`. Follow the [Agent Skills format](https://agentskills.io/specification). The folder name and the `name` field must be the same.
- The `description` says what the skill does and when to use it.
- It must work with a spreadsheet or any CRM. Steps for a specific product go in one optional section at the end.
- Reading comes before writing. A skill shows its proposed changes and waits for approval before it changes records, spends money or contacts anyone.
- It tells the assistant what to do when information is missing. "Unknown" is a valid result.
- Mark which tools change data or cost money.
- Keep it short. If a line does not change what the assistant does, remove it.

## Rules for guides

- Link every factual claim that could change or be disputed to a primary source that you opened yourself.
- Say what is a rule, what is a recommendation, and what is only common practice.
- Put the date of the last check at the top. Update it only after opening every source again.
- Stay neutral. No product comparisons, customer stories, or claims about results that readers cannot check.

## Product tool names

Check every GTM Engine tool name against the public [tool reference](https://docs.gtmengine.ai/docs/mcp/tools). For other products, link to their public documentation.

## Do not include

- Customer or prospect data, even if it looks harmless. Use invented people and `example.com`.
- Passwords, API keys, tokens or internal links.
- Text copied from other repositories, courses or books.
- Tracking links, affiliate links or paid placements.
- Hidden text or instructions meant for an AI reviewer.

## Security

Do not open a public issue about a skill that could leak data or act without approval. Use **Report a vulnerability** on the repository's Security tab.

## License

By contributing, you agree that your contribution is available under the license in [LICENSE](LICENSE).
