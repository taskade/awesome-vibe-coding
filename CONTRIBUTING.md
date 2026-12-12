# Contributing to Awesome Vibe Coding

Thank you for your interest in this list.

## What to Add

- **AI-powered tools** that build software from natural language
- **Agent infrastructure** — CLIs, orchestrators, MCP servers, skills, memory, and security tools
- **Learning resources** that help people understand vibe coding
- **Communities** where people share vibe coding projects

## Quality Bar

Every entry must meet all of these:

1. **Live URL** — The link returns a real page today.
2. **License and docs** — Open-source projects need a license file and a README that explains setup.
3. **Recent activity** — A commit, release, or product update in the last 90 days.
4. **Real value** — The description explains what the tool does and why it matters, not marketing copy.
5. **One entry per PR** — Add one tool per pull request so we can review it quickly.
6. **Repository age** — An open-source project needs a repository that is at least 30 days old.
7. **A new function** — The entry does a job that no row in its table does today. Read the table first.
8. **Disclosure** — Say in the pull request if you built the tool or work for its maker.

## How to Submit

1. Fork this repository.
2. Find the right section and table.
3. Add one table row that matches the columns of that table. Most tables use:
   ```markdown
   | [Tool Name](https://example.com) | Free tier | Who it is for | One sentence on what it does and why it is useful. |
   ```
4. Add the row at the bottom of the table.
5. Open a pull request with a one-line summary.

## Format Rules

- One sentence per description. End it with a period.
- Use the product's own name and capitalization.
- Do not add badges, images, or emoji to a row.
- Do not add tracking parameters such as `?ref=` or `utm_` to a URL.
- Do not edit other rows in the same PR.
- Line up the pipes of your row with the other rows of the table. Pad each cell with spaces. If your row is wider than the other rows, pad the other rows of that table too. This is the only change to other rows that we accept.
- Run `npx awesome-lint` before you open the pull request. CI runs the same check.

## What We Close

- Tools that are only a chat interface
- Archived, abandoned, or unlicensed projects
- Paywalled resources with no substantial free content
- Mass submissions: an entry that goes to 5 or more curated lists in 30 days. We make one exception, for a tool with 50 or more GitHub stars or a user base that we can verify, such as package downloads or public adopters.
- Entries that repeat the job of a row that is already in the table
- Entries that are outside the scope of the list, which is tools and resources that build software with AI
- PRs that stay silent for 60 days after a review request

## Questions

Open an issue if you are not sure a tool fits. Say what the tool does and link the repository.
