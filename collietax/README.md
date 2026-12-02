# CollieTax

CollieTax gives your AI agent a bookkeeping and tax service. It keeps a business's books from its bank and card statements and shows its reports; it prepares federal and California payroll returns and business forms (Forms 941, 940, W-2, 1099, 1095-C and others) and extensions for you to review and confirm; and it gets you an annual income tax return prepared by CollieTax's Enrolled Agents and reviewed and signed by a CPA licensed by the California Board of Accountancy or an IRS Enrolled Agent, for the United States only.

## Use it

Install the plugin, then sign in to your CollieTax account: in claude.ai and Cowork, connect CollieTax on the plugin's Connectors tab; in Claude Code, from `/mcp`; in Codex, with `codex mcp login collietax`. Then, in a conversation:

- send a bank or card statement and ask your AI agent to keep your books;
- send a payroll report and ask it to prepare your quarterly Form 941;
- say you want your taxes done, and it applies, signs you up and gathers what your CPA or EA needs.

## What it runs

The plugin holds three skills, which are instructions your AI agent reads, and the address of one MCP server, https://collietax.com/api/mcp. It has no scripts, hooks or programs. The skills tell your AI agent to:

- call the CollieTax MCP server's tools, under the account you signed in with;
- look in your files and your email, where the app it runs in can reach them, for your bank and card statements and last year's tax return; and, only when you agree, create a recurring task in that app that checks your Gmail for a statement and records it, with a repeating event for it in your calendar when the app can write there;
- upload a document, when it has a shell that reaches collietax.com, by an HTTP PUT (for example with `curl`) to an upload URL on collietax.com that a CollieTax tool returned; without one, it gives you a CollieTax page where you pick the file yourself;
- read CollieTax's price list, https://collietax.com/pricing.md, when you ask what a service costs;
- tell you how to update this plugin when a CollieTax tool result names a newer version of the skills. It never updates the plugin itself: you start every update, with the plugin commands of the app it runs in (in Claude Code, `claude plugin marketplace update` and `claude plugin update`; in Codex, `codex plugin marketplace upgrade` and `codex plugin add`).

## Data

Your AI agent sends the CollieTax MCP server what you tell it and what it reads from your documents and email (transactions, payroll figures, questionnaire answers), and uploads the documents themselves (statements, payroll reports, tax forms) to collietax.com. The plugin sends nothing anywhere else.

CollieTax keeps your books until you delete them or close your account, and your tax returns, filed forms, their documents and your payment records for at least seven years. It sends a form to the IRS only after you confirm it, and your tax professional files your income tax return only after you sign it. It does not send W-2s to the Social Security Administration: you download the file from the form's review page and upload it there yourself. It sends no California form to the EDD yet. Its privacy policy, https://collietax.com/privacy, says what it collects, who receives it and how long it keeps it. To disconnect an AI agent, write to hello@collietax.com.

## Who does the licensed work

- **Income tax returns**: CollieTax's Enrolled Agents prepare the return from what you and your AI agent send, and it is reviewed and signed by one of CollieTax's licensed tax professionals (Certified Public Accountants licensed by the California Board of Accountancy, and Enrolled Agents enrolled to practice before the IRS), for the United States only, under an engagement letter you sign. Who they are: https://collietax.com/about#about-team. License numbers are not printed here. No California or IRS rule asks a CPA or an Enrolled Agent to show a license number on a website: the California Board of Accountancy's advertising rule (16 CCR §63) bars only false or misleading advertising, and IRS Circular 230 §10.30 names no number. Each regulator keeps a public lookup instead, where anyone checks a license by the professional's name: the California Board of Accountancy's (https://search.dca.ca.gov/) for a CPA, and the IRS Directory of Federal Tax Return Preparers (https://irs.treasury.gov/rpo/rpo.jsf) for an Enrolled Agent.
- **E-filed forms**: Dolphi, Inc., which operates CollieTax, sends a batch of an IRS form to the IRS, as an Authorized IRS e-file Provider, only once it is confirmed on its CollieTax review page. It files for the United States only. The IRS tells e-file providers never to share their e-file numbers (IRS Publication 3112), so CollieTax does not publish them.
- Your AI agent and the CollieTax tools give no tax advice: they keep your books, prepare forms for you to confirm, and gather what your tax professional needs.

## Money

No CollieTax tool moves money. Money moves only when you act on a CollieTax page, signed in to your account:

- **Forms**: you read a batch of forms on its review page and select Confirm. Confirm sets aside the batch's fee, if it has one, from your CollieTax credits: a form the agency accepts spends its part, and a form it rejects, or a batch you withdraw, gives it back. Only a confirmed batch is filed. A tax payment by bank withdrawal that an IRS return carries uses the bank account you gave, and the IRS takes it only after the return you confirmed is filed.
- **A tax return**: signing your engagement letter, which states the fee, the retainer and the final invoice, makes the retainer due. Your credits pay what they can, and an invoice asks for the rest; the final invoice comes as the letter says.
- **A bookkeeping plan**: you start or upgrade a plan on your Billing page, where the confirmation shows the price and that the plan renews each month, or CollieTax's team sets a plan you asked for there.
- **Credits**: you add them by paying an invoice, by card or by bank transfer.
