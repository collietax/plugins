# CollieTax

CollieTax gives your AI agent a bookkeeping and tax service. It keeps a business's books from its bank and card statements and shows its reports.

## Use it

Install the plugin, then sign in to your CollieTax account: in claude.ai and Cowork, connect CollieTax on the plugin's Connectors tab; in Claude Code, from `/mcp`; in Codex, with `codex mcp login collietax`. Then, in a conversation:

- send a bank or card statement and ask your AI agent to keep your books.

## What it runs

The plugin holds one skill, which holds instructions your AI agent reads, and the address of one MCP server, https://collietax.com/api/mcp. It has no scripts, hooks or programs. The skill tells your AI agent to:

- call the CollieTax MCP server's tools, under the account you signed in with;
- look in your files and your email, where the app it runs in can reach them, for your bank and card statements and last year's tax return; and, only when you agree, create a recurring task in that app that checks your Gmail for a statement and records it, with a repeating event for it in your calendar when the app can write there;
- upload a document, when it has a shell that reaches collietax.com, by an HTTP PUT (for example with `curl`) to an upload URL on collietax.com that a CollieTax tool returned; without one, it gives you a CollieTax page where you pick the file yourself;
- read CollieTax's price list, https://collietax.com/pricing.md, when you ask what a service costs;
- tell you how to update this plugin when a CollieTax tool result names a newer version of the skills. It never updates the plugin itself: you start every update, with the plugin commands of the app it runs in (in Claude Code, `claude plugin marketplace update` and `claude plugin update`; in Codex, `codex plugin marketplace upgrade` and `codex plugin add`).

## Data

Your AI agent sends the CollieTax MCP server what you tell it and what it reads from your documents and email (transactions and facts about the business), and uploads the documents themselves (statements, receipts and other business documents) to collietax.com. The plugin sends nothing anywhere else.

CollieTax keeps your books until you delete them or close your account, and your payment records for at least seven years. Its privacy policy, https://collietax.com/privacy, says what it collects, who receives it and how long it keeps it. To disconnect an AI agent, write to hello@collietax.com.

## Tax advice

Your AI agent and the CollieTax tools give no tax advice: they keep your books.

## Money

No CollieTax tool moves money. Money moves only when you act on a CollieTax page, signed in to your account:

- **A bookkeeping plan**: you start or upgrade a plan on your Billing page, where the confirmation shows the price and that the plan renews each month, or CollieTax's team sets a plan you asked for there.
