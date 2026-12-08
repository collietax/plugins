# CollieTax: bookkeeping, 1099s, W-2s and tax returns in your AI agent

CollieTax is a bookkeeping and tax service for a US business and its owner. Your AI agent connects to it through the CollieTax MCP server, https://collietax.com/api/mcp, to keep a business's books from its bank and card statements, prepare payroll returns, [file 1099s and W-2s](https://collietax.com/information-returns) once you confirm them, and get you an annual income tax return prepared by CollieTax's Enrolled Agents and reviewed and signed by a CPA licensed by the California Board of Accountancy or an IRS Enrolled Agent, for the United States only. You sign in with OAuth; there are no API keys. More at https://collietax.com.

This repository is the CollieTax plugin for Claude Code, claude.ai, Claude Cowork and Codex. It brings the CollieTax connector and its skills; what they run, what they send where, who does the licensed work and when money moves are in [its README](collietax/README.md).

## Install

- **claude.ai and Claude Cowork**: in Customize > Plugins, choose Add > Add marketplace and enter `collietax/plugins`, and turn on Sync automatically so new versions arrive by themselves. Add the CollieTax plugin, then add and connect CollieTax on its Connectors tab. It reaches Claude Code on the same account too.
- **Claude Code**:

      claude plugin marketplace add collietax/plugins
      claude plugin install collietax@collietax

  Then run `/reload-plugins --force` and sign in to CollieTax from `/mcp`. To get new versions by themselves, turn on auto-update for the collietax marketplace under `/plugin` > Marketplaces.
- **Codex**:

      codex plugin marketplace add collietax/plugins
      codex plugin add collietax@collietax
      codex mcp login collietax

- **Any agent that reads skills**, with [skills.sh](https://skills.sh), whose installer is the `skills` package on npm (source: https://github.com/vercel-labs/skills), pinned here to version 1.10.0: `npx skills@1.10.0 add collietax/plugins`, then connect https://collietax.com/api/mcp as an MCP server.

Any other AI agent: https://collietax.com/mcp/START.md.

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

This repository is built from CollieTax's source; changes made here are replaced by the next release.
