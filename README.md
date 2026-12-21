# 🌐 haze-browser

[🇹🇷 Türkçe](docs/README.tr.md)

**Lets your AI assistant read web pages in a clean browser that knows nothing about you.**

You want your assistant to look something up, but not in the browser where your mail and bank are open. This gives it a separate, empty one and hands back only the text.

> 🗺️ **Planned: there is no code here yet.**

## Is it for you?

- Your assistant answers from old knowledge and should check the page instead
- You collect prices, tables or news from pages
- You do not want an AI near your own logged-in browser

## What it will look like

```text
in:   the address of a product page
out:  the article text, the price table and the source
```

## How it will behave

- Starts every task in a new session, without the accounts and cookies of the one before.
- Returns the main text and tables with their source, without menus and ads around them.
- Only reads pages. A connection for AI assistants (MCP) is planned.

Built with: Chromium

The code, its license and an installation guide will arrive together. Have a case it should cover? Open an issue, in
English or Turkish.

More projects and videos: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
