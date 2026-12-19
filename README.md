# Know Gift Ideas

Gift ideas from the Know app's catalogue of UK retailers, right in Claude. Ask for a present for anyone ("something for my dad who loves cooking, under £40") and Know shows product cards with prices and retailers, and can compare products side by side.

## What it does

1. Ask Claude for gift ideas, for example "a present for my dad who loves cooking, under £40".
2. Claude searches the Know Gift Ideas catalogue of UK retailers and shows real products with prices, retailers and links.
3. Ask follow-ups to narrow down, see details or compare products side by side.

Works in Claude, Claude Code and Cowork. No account or setup needed.

## Install

In Claude Code:

```
/plugin marketplace add onlineher0/know-gift-ideas
/plugin install know@know-gift-ideas
```

## What this plugin contains

- `skills/know-gift-ideas/SKILL.md`: instructions telling Claude when to use the tools and how to present results.
- A connection to the hosted Know Gift Ideas service at https://gifts.tryknow.app/mcp/claude. Nothing runs on your computer.

## Affiliate links disclosure

Product links are affiliate links through Awin. We earn a commission on some links, at no extra cost to you. Our ranking does not use commission: results are not ordered by what partners pay.

## Data handling

- No accounts and no sign-in.
- The service receives only the search details Claude sends (such as recipient, occasion, interests, budget or search words). It does not receive your conversation. Search words are free text and the service does not ask for your name, email address or postal address, so please do not put personal details in a search.
- Searches are not saved to a database or file. To answer repeat searches faster, recent search details and results stay in server memory. After 6 hours an entry is no longer used; it is deleted at the next search or when the server shuts down, whichever comes first.
- The click record holds only the time, product, source and a crawler flag. It holds no IP address or other personal data.
- The service runs on Vercel, which processes your IP address to deliver each request. Vercel's request logs record details such as your IP address, the address requested, the time and your browser's user agent, for a limited period set by our hosting plan.
- Awin and retailers may set affiliate cookies when you follow a product link.
- Service providers: Vercel (hosting and request logs), Supabase (product catalogue search).

## Tools

Find gifts, search products, compare products, product details and gift categories.

## Support

- Report a problem or ask a question: https://github.com/onlineher0/know-gift-ideas/issues

## Links

- Documentation: https://github.com/onlineher0/know-gift-ideas#readme
- Source repository: https://github.com/onlineher0/know-gift-ideas
- Website: https://tryknow.app
- Connector: https://gifts.tryknow.app/mcp/claude
- Privacy policy: https://gifts.tryknow.app/privacy
