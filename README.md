# Secondhand Marketplace

Shop Facebook Marketplace, eBay, Depop and Poshmark from Claude or Grok Bot. Ask for what you want in plain words, like "a mid-century dresser under $250 near Denver, CO" or "Lululemon Align leggings, size 6, under $60", and get real listings with prices, photos and a link to each one.

## What it does

- Searches live listings on Facebook Marketplace (local pickup around a city you name), eBay, Depop and Poshmark.
- Filters by price, condition, brand, size, color, delivery and how recently an item was listed, where the marketplace supports it.
- Opens a listing to read its full description and see every photo, so your assistant can check condition for you.
- Ranks the local listings worth the trip when you ask for the best deal near you.
- Never buys, makes offers or messages sellers. You follow the link to do that yourself.

## How to use it

Install the plugin, then ask Claude or Grok Bot to find something. In Grok Bot you can also add `https://secondhandmcp.com/mcp` as a custom connector under Connect apps. The first time, you're asked to sign in to Secondhand MCP with your email or Google account. A free account comes with a few searches each month. Paid plans add more searches and marketplaces; see [secondhandmcp.com/pricing](https://secondhandmcp.com/pricing).

Try:

- "Find a Herman Miller Aeron chair under $1,000 near Seattle, WA"
- "What's the best road bike under $600 near Denver, CO? Only show ones worth the trip."
- "Search Poshmark for a Levi's trucker jacket, size M, under $80"
- "What's a used Nintendo Switch OLED going for on eBay?"

## What's in it

- `.mcp.json` connects your assistant to the Secondhand MCP server at `https://secondhandmcp.com/mcp`.
- `skills/shop-secondhand/SKILL.md` tells it how to shop well: where to search, how to word a search, when to widen it, and to link every listing.

The plugin runs no code on your computer and installs nothing.

## What data it sends

Everything goes to the Secondhand MCP server at secondhandmcp.com, run by Sooks Labs LLC. When you search, your assistant sends what you're looking for, the city and any filters. When you open a listing, it sends that listing's ID. Secondhand MCP runs the search on the marketplaces and returns the listings.

Secondhand MCP keeps your account (your email address, your plan and how much of it you've used) and, for one year, each search you make: what you searched for, the city, which marketplaces were searched and how many listings came back. It doesn't save a search that looks like an email address, phone number, ZIP code or link. It never sees your conversation, only what your assistant sends to it. Full details are in the [privacy policy](https://secondhandmcp.com/privacy).

## Support

Email support@secondhandmcp.com or visit [secondhandmcp.com/support](https://secondhandmcp.com/support).

## License

MIT
