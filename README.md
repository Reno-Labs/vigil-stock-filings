# Vigil Stock Filings

Ask Claude who bought or sold a US stock. The answer comes from public filings, with their dates and links. Trades by insiders and members of Congress show the trade date, the filing date and the filing itself. A fund's report shows positions at the end of a quarter, not trade dates. A planned insider sale links to the company's list of such notices at the SEC.

## Example prompts

- `/stock-filings:filings NVDA`: which insiders and members of Congress traded it, and which insiders plan to sell.
- `/stock-filings:filings what did Berkshire Hathaway change last quarter`: new, added, cut and sold positions from its 13F.
- "Did any House member and any insider buy the same stock lately?": checks one stock you name, or the eight that House members bought most in the last 90 days.

## What is in this plugin

One skill, written in Markdown, and the address of the Vigil Filings connector. No scripts, no hooks, nothing to install. The connector only reads. It cannot trade and it does not see your brokerage account.

## Install

In Claude Code:

```
/plugin install stock-filings --marketplace Reno-Labs/vigil-stock-filings
```

## Sign-in and cost

Claude asks you to connect Vigil once. Choose "Continue free"; you need no account. If you already have a Vigil API key, you can use it there to get more rows per answer. Calls then count against that key's plan, except lookups of Congress trades, which are free.

## What it cannot tell you

Filings come late: insiders have two business days, members of Congress up to 45 days, funds about 45 days after the quarter ends. Congress reports amounts as ranges. Congress reports filed on paper are not included, and some electronic ones are missing. It cannot list which funds hold a stock: ask about one fund at a time, from the first quarter of 2021 on.

This is information from public filings, not investment advice.

## Privacy

Your questions go to Claude. Claude sends the ticker, name or dates it needs to the Vigil connector, which looks them up on our server. Our server logs record those requests as they arrive from the connector, not from your device. For each session, the connector also records in our usage statistics a random session number, the name and version of your Claude software, which tool ran, whether it worked and how long it took, and any click on its link to get an API key. The lookup and the answer are not part of those statistics. A Vigil API key you connect is stored encrypted. Privacy policy: https://renolabshq.com/vigil/privacy

Made by Reno Labs, who also make the Vigil app: https://vigilstocks.com

## Licence

MIT
