# Awesome AI skills and prompts

A short, checked list of Claude skills, agent skills, reusable system prompts, MCP prompt servers, and the tools for managing them.

This list is maintained by the team behind [AI Monsoon](https://aimonsoon.com), which also appears once in it, under [Tools for managing them](#tools-for-managing-them). It's useful without AI Monsoon. Every entry is held to the same rules, ours included. Pull requests are welcome: see [Contributing](#contributing).

## Contents

- [How to read this list](#how-to-read-this-list)
- [Claude skills](#claude-skills)
- [Agent skills](#agent-skills)
- [Reusable system prompts](#reusable-system-prompts)
- [MCP prompt servers](#mcp-prompt-servers)
- [Tools for managing them](#tools-for-managing-them)
- [Tested skills](#tested-skills)
- [Contributing](#contributing)
- [Safety](#safety)
- [Licence](#licence)

## How to read this list

- Every entry was fetched on 6 December 2026: the link works, and the description below matches what the page says about itself.
- An entry marked **(link only)** loaded, but its content is rendered by scripts, so we have not read past its title and summary.
- **Listed does not mean tested.** Nothing here is called tested unless it appears in [Tested skills](#tested-skills) with a record of who ran it, where and when. That section is empty so far.
- **Listed does not mean audited.** Skills can include scripts. Read [Safety](#safety) before you install any.
- Entries are in alphabetical order within each section.

## Claude skills

Skills for Claude (Anthropic) in claude.ai, Claude Code and the API, and the documentation for writing your own.

### Skills you can read and copy

- [anthropics/skills](https://github.com/anthropics/skills) - Anthropic's public repository of example skills, including the docx, pdf, pptx and xlsx document skills, plus the Agent Skills spec and a template. Licences differ by skill folder.
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) - Marketing skills for Claude Code and other agents, covering conversion optimisation, copywriting, SEO and analytics. MIT licence.
- [doc-coauthoring](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) - Anthropic's skill for a structured workflow to co-author documentation, proposals and specs.
- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) - Anthropic's skill for visual design guidance when building or reshaping a UI.
- [mcp-builder](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) - Anthropic's guide skill for building MCP servers in Python or TypeScript.
- [obra/superpowers](https://github.com/obra/superpowers) - A skills framework and software development methodology for coding agents, with install steps for Claude Code, Codex, Cursor and others. MIT licence.
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Anthropic's skill for creating new skills, improving existing ones and measuring how they perform.
- [trailofbits/skills](https://github.com/trailofbits/skills) - Trail of Bits skills for security research, vulnerability detection and audit workflows. CC-BY-SA-4.0.
- [trailofbits/skills-curated](https://github.com/trailofbits/skills-curated) - Community skills that Trail of Bits says its staff reviewed before listing. Last updated July 2026.
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Anthropic's skill for testing local web apps with Playwright.
- [imba-agent](https://github.com/IMBAwallet/agent-mcp/tree/main/skills/imba-agent) - MIT-licensed skill & hosted MCP servers (keyless docs + Ed25519 prepaid spend) for virtual Visa/Mastercard cards, 150+ country travel eSIMs, 20,000+ gift cards, and KYT screening with zero crypto-withdrawal endpoints.

### Lists of Claude skills

- [abubakarsiddik31/claude-skills-collection](https://github.com/abubakarsiddik31/claude-skills-collection) - A collection of official and community Claude skills, sorted into categories.
- [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) - A community list of Claude skills by category, from documents to security testing.
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) - A large community list of Claude skills, resources and tools.
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) - A community list of Claude skills and resources, with a focus on Claude Code. Last updated April 2026.

### Documentation from Anthropic

- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) - How skills work, how they are structured, where they run, and the security advice.
- [Anthropic's marketplaces](https://code.claude.com/docs/en/plugins/anthropic-marketplaces) - The official and community plugin marketplaces for Claude Code, and how to add them.
- [Create custom skills](https://claude.com/docs/skills/how-to) - Writing a SKILL.md file, adding resources, packaging a ZIP and testing it.
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) - How to write skills that Claude can find and use well.
- [Skills](https://claude.com/skills) - Anthropic's overview of skills for Claude.
- [Skills in Claude Code](https://code.claude.com/docs/en/skills) - Creating, managing and sharing skills in Claude Code.
- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) - Turning skills on, uploading your own, and downloading a copy, in claude.ai.

## Agent skills

Skills in the open Agent Skills format, which more than one AI product reads.

- [Agent Skills](https://agentskills.io) - The home of the open Agent Skills standard, which Anthropic developed and released.
- [Agent Skills specification](https://agentskills.io/specification) - The SKILL.md format: required fields, limits and folder layout.
- [agentskills/agentskills](https://github.com/agentskills/agentskills) - The specification and documentation repository, including the `skills-ref` reference tool for validating a skill. Apache-2.0.
- [Build skills (Codex)](https://developers.openai.com/codex/skills) - OpenAI's guide to skills in Codex. **(link only)**
- [Equipping agents with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) - Anthropic's engineering post on why skills exist and how they load.
- [github/awesome-copilot](https://github.com/github/awesome-copilot) - Community-contributed instructions, agents and skills for GitHub Copilot. MIT licence.
- [sagargupta16/awesome-skills](https://github.com/sagargupta16/awesome-skills) - A list of agent skills where automated checks require a valid SKILL.md, a licence and recent activity. CC0.
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) - A large list of skills from company teams and the community, for several coding agents. It states that listed skills are not audited. MIT licence.
- [What are Agent Skills? (Google Cloud)](https://cloud.google.com/discover/ai-agent-skills) - An explainer on skills as reusable packages of instructions for agents.

## Reusable system prompts

System prompts and prompt collections published by their authors. We don't list system prompts that were extracted or leaked from products.

- [Claude system prompts](https://platform.claude.com/docs/en/release-notes/system-prompts) - The system prompts Anthropic uses in claude.ai and its apps, published by Anthropic with release notes.
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) - Guides, papers and notebooks on prompt engineering and context engineering. MIT licence.
- [Prompt engineering overview (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) - When prompt engineering is the right fix, with prompting techniques and tutorials.
- [prompts.chat](https://prompts.chat) - A free, open-source library of prompts, formerly Awesome ChatGPT Prompts. Its source is at [f/prompts.chat](https://github.com/f/prompts.chat).

## MCP prompt servers

MCP (Model Context Protocol) lets an AI app connect to other services. These are servers, and docs about servers, that hand prompts to an AI app. AI Monsoon's own MCP server is described in its single entry under [Tools for managing them](#tools-for-managing-them).

- [Model Context Protocol: Prompts](https://modelcontextprotocol.io/specification/latest/server/prompts) - The specification for how servers expose prompt templates to clients.
- [MCP Registry](https://registry.modelcontextprotocol.io) - The official registry of published MCP servers. **(link only)**
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) - Reference MCP servers maintained by the MCP steering group, for learning rather than production.
- [minipuft/claude-prompts-mcp](https://github.com/minipuft/claude-prompts-mcp) - Self-hosted. Reusable prompt templates, multi-step chains and quality gates, with versioning and rollback. MIT licence.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - A large community list of MCP servers. MIT licence.
- [sparesparrow/mcp-prompts](https://github.com/sparesparrow/mcp-prompts) - Self-hosted. Stores, searches and serves prompt templates, with tools to add, update and delete them. MIT licence.
- [vasayxtx/mcp-prompt-engine](https://github.com/vasayxtx/mcp-prompt-engine) - Self-hosted. Serves Go-template prompts with variables, partials and hot reload. MIT licence.

## Tools for managing them

- [AI Monsoon](https://aimonsoon.com) - A hosted library for prompts, skills and collections, made by the maintainers of this list. Skills are stored as a SKILL.md plus files, with per-file version history, import and export as .md or .zip (an exported skill uploads to claude.ai as it is), and a share link. It stores skill files but doesn't run their scripts. Any MCP-compatible AI app connects at `https://aimonsoon.com/api/mcp` with OAuth and no API key. It's hosted and paid after a 14-day free trial, so it's the wrong pick if you want something self-hosted or open source. Version compare and restore is on Plus and Pro. See [pricing](https://aimonsoon.com/pricing).
- [Create a marketplace (Claude Code)](https://code.claude.com/docs/en/plugins/create-marketplace) - How to publish your own catalogue of Claude Code plugins from a GitHub repository.
- [Langfuse prompt management](https://langfuse.com/docs/prompt-management/overview) - Open-source prompt storage, versioning and retrieval for AI applications, aimed at developers.
- [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) - Test your prompts, agents and RAG setups, and compare models. MIT licence.
- [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref) - The reference tool that validates a skill folder against the Agent Skills specification.

### Sample skill from the maintainers

A shortened excerpt of the decision-log skill from AI Monsoon's own library, shown so you can see a small, plain skill. Name and description are the skill's two required fields; the rest is its SKILL.md. It isn't in [Tested skills](#tested-skills), because nobody has run it through that process. Cuts are marked [...]. A longer public sample, with the entry template, is at [this share link](https://aimonsoon.com/shared/skills/05a70ec7e192362f4cf95762064958f9).

```
Name: decision-log
Description: Use when a decision has just been made, or when someone says "log this decision", "why did we choose X" or "write this up so we remember". Records the decision together with WHY: context, options considered, the reason, the expected outcome, a review date and an owner.

# Decision log

## Steps
1. Collect the facts. Ask for anything missing, one question at a time: [...] Never guess a name, date or number.
2. Write the entry in exactly this shape: [template with Date, Owner, Status, Context, Options considered, Decision and reason, Expected outcome, Review on]
3. Keep it honest. [...] Do not invent options, numbers, quotes or reasons.
4. Keep it short. One page at most. Plain words, no jargon.
[...]

## Do not
- Do not log a decision that has not been made. Mark it "Proposed" and say who decides.
[...]
```

## Tested skills

**None are listed yet.** Tested skills will be added here as they're checked, each with its record.

A skill counts as tested only when all of these are true and written in its record:

1. A named person ran it on at least three real tasks, in a named app and version.
2. They read every file in the skill, scripts included, and noted any network calls.
3. The record gives the date, the app and version, the requests used, what came out, and what went wrong.
4. The skill's licence is stated.

If a skill fails a test, it gets a record too. Failures are useful. To submit a tested skill, open a pull request or an issue that gives each of the fields above.

## Contributing

Thank you for helping keep this list useful. Please read all of this before you open a pull request.

### What gets in

An entry must meet all of these:

1. **It's real and public.** The link works, and anyone can read the page without signing in or paying.
2. **It fits a section.** Claude skills, agent skills, reusable system prompts, MCP prompt servers, or tools for managing them.
3. **It's maintained.** The repository was updated in the last 12 months and isn't archived or marked deprecated. Official documentation pages are exempt from the date rule.
4. **It states a licence** if it's a skill, a prompt collection or a server you can copy or run. Lists that only link out don't need one.
5. **It's useful without a product.** A paid tool is fine, but the entry must say whether it's free, paid or hosted, link to its pricing, and say who should pick something else.
6. **It's published by its author or vendor.** No system prompts extracted or leaked from a product.
7. **It's one entry per project.** Sub-folders of a repository are fine when they are skills in their own right.
8. **It doesn't hide anything.** No referral or affiliate links. If you're connected to the project, say so in your pull request.

### What stays out

- Repositories with no README, or whose README doesn't say what to do with the skill.
- Skills that run scripts and say nothing about it.
- Entries whose main purpose is promotion, and bulk-generated collections with no review.
- Dead links, archived or deprecated repositories, and anything that stops meeting the rules above. We re-check the list monthly and remove entries that fail.

### How to add an entry

1. Fetch the link yourself and read the README or page.
2. Add one line in the right section, in alphabetical order, in this form:

   ```markdown
   - [Name](https://example.com) - What it is, in one sentence. Licence, if it has one.
   ```

3. Start the description with a capital letter, end it with a full stop, and keep it neutral. Say what it is, not that it's the best.
4. Don't write "tested" in a description. Tested skills go in the Tested skills section, with their record.
5. In your pull request, say how you checked the entry, and tick each item:

   ```markdown
   - [ ] I fetched the link today and it works
   - [ ] I read the README or page
   - [ ] It was updated in the last 12 months, or is official documentation
   - [ ] It states a licence, or only links out
   - [ ] No referral links, and I've said if I'm connected to the project
   - [ ] I haven't described it as tested
   ```

6. Run [awesome-lint](https://github.com/sindresorhus/awesome-lint) if you can. We'll run it too.

### About the AI Monsoon entry

AI Monsoon's maintainers wrote this list, and AI Monsoon is listed once, under Tools for managing them. It's held to the same rules as everything else. Anyone can open an issue or pull request to correct it or to challenge it.

## Safety

A skill can tell an app to call tools or run code. Anthropic's advice is to use skills only from sources you trust, and to read every file in a skill before you use it, scripts and bundled resources included. Look for unexpected network calls and for anything that doesn't match what the skill says it does. A place on this list, or on any other, is a filter and not a security review. Read the [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) for Anthropic's full guidance.

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related or neighbouring rights to this list under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). See [LICENSE](LICENSE).
