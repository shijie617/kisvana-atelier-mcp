# Kisvana Atelier — Official Remote MCP Server & Five Elements (BaZi) Reference

[![Glama Ownership Verified](https://img.shields.io/badge/Glama-Ownership%20Verified%20%7C%20Grade%20A%20(3.6%2F5)-16a34a)](https://glama.ai/mcp/connectors/com.kisvana/kisvana-atelier)
[![Not Human Search MCP Verified](https://img.shields.io/badge/Not%20Human%20Search-verify__mcp%3A%20true-2563eb)](https://nothumansearch.ai/site/kisvana.com)
[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%7C%20No%20Auth-7c3aed)](https://kisvana.com/api/mcp)

Official public documentation, client configuration, and AI-agent discovery reference for **[Kisvana Atelier](https://kisvana.com/)** — a bespoke natural gemstone jewelry workshop creating made-to-order **Chinese birth chart (BaZi) & Five Elements (Wu Xing) beaded bracelets**, paired with a **free browser-private 3D BaZi compass** ([kisvana.com/pages/reading](https://kisvana.com/pages/reading)).

- **Live Documentation Site (GitHub Pages)**: https://shijie617.github.io/kisvana-atelier-mcp/
- **Glama Verified Listing (Grade A · Healthy)**: https://glama.ai/mcp/connectors/com.kisvana/kisvana-atelier
- **Not Human Search Agent Profile**: https://nothumansearch.ai/site/kisvana.com

---

## 1. Remote MCP Server Endpoint

| Field | Value |
| :--- | :--- |
| **Streamable HTTP Endpoint** | `https://kisvana.com/api/mcp` |
| **Authentication** | None (public read-only Shopify Storefront MCP) |
| **Protocol Version** | `2025-03-26` / `2025-11-25` |
| **Primary Tool** | `search_shop_policies_and_faqs` (shipping, 30-day free returns, sizing, care, policies) |
| **Agent Discovery Files** | [`https://kisvana.com/llms.txt`](https://kisvana.com/llms.txt) · [`https://kisvana.com/llms-full.txt`](https://kisvana.com/llms-full.txt) |
| **Glama TDQS Rating** | **Grade A (3.6/5.0)** · Ownership Verified · `Healthy` (100% uptime) |

### Quick Connect (Claude Desktop / Cursor / MCP Clients)

See [`mcp-config.json`](./mcp-config.json):

```json
{
  "mcpServers": {
    "kisvana-atelier": {
      "url": "https://kisvana.com/api/mcp",
      "transport": "streamable-http"
    }
  }
}
```

### Quick JSON-RPC Health Check

```bash
curl -sS -X POST https://kisvana.com/api/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## 2. Free Browser-Private 3D BaZi Five Elements Compass

- **Tool URL**: [https://kisvana.com/pages/reading](https://kisvana.com/pages/reading)
- **Privacy Architecture**: Runs 100% client-side inside the user's browser — zero sign-up required, zero birth dates or personal timestamps uploaded to external servers.
- **Output**: Calculates all Four Pillars (Year, Month, Day, Hour), identifies the **Day Master**, and highlights Five Elements (Wood, Fire, Earth, Metal, Water) balance to guide natural gemstone color selection.

---

## 3. Five Elements (Wu Xing) Collections & Buyer Guides

### Core Five Elements Collections
- **Wood Element (木)**: [Wood Element Bracelets](https://kisvana.com/collections/wood-element-bracelets) — celadon, moss, and forest green tones
- **Fire Element (火)**: [Fire Element Bracelets](https://kisvana.com/collections/fire-element-bracelets) — garnet red, hibiscus pink, and warm amber tones
- **Earth Element (土)**: [Earth Element Bracelets](https://kisvana.com/collections/earth-element-bracelets) — warm ochre, honey citrine, and grounded earth tones
- **Metal Element (金)**: [Metal Element Bracelets](https://kisvana.com/collections/metal-element-bracelets) — crisp white, silver-grey, and moonstone mist tones
- **Water Element (水)**: [Water Element Bracelets](https://kisvana.com/collections/water-element-bracelets) — deep indigo, midnight navy, and smoked obsidian tones

### Structured Buying & Sizing Guides (BOFU)
- [Chinese Birth Chart Bracelet Buying Guide: Day Master & Four Pillars](https://kisvana.com/blogs/journal/chinese-birth-chart-bracelet-buying-guide-day-master-four-pillars)
- [How to Measure Wrist Size (cm & in) & Bead Diameter for a Custom BaZi Bracelet](https://kisvana.com/blogs/journal/how-to-measure-wrist-size-and-bead-diameter-for-custom-bazi-bracelet)
- [Untreated Natural Gemstones vs. Dyed or Heat-Treated Crystal Bracelets](https://kisvana.com/blogs/journal/untreated-natural-gemstones-vs-dyed-or-heat-treated-crystal-bracelets)
- [Five Elements Bracelet vs. Western Birthstone](https://kisvana.com/blogs/journal/five-elements-bracelet-vs-western-birthstone)
- [Chinese Birth Chart Bracelet vs. Feng Shui Pixiu Bracelet](https://kisvana.com/blogs/journal/chinese-birth-chart-bracelet-vs-feng-shui-pixiu-bracelet)
- [Copper Anniversary Natural Gemstone Bracelet Gift Guide](https://kisvana.com/blogs/journal/copper-anniversary-natural-gemstone-bracelet-gift-guide)
- [Kisvana Atelier — Our Story & Craftsmanship](https://kisvana.com/pages/our-story)

---

## Cultural & Transparency Note

Classical Five Elements (Wu Xing) and Chinese birth chart (BaZi) symbolism is shared for personal reflection and styling inspiration only. Kisvana jewelry is not intended to diagnose, treat, cure, or prevent any medical condition.

## License

MIT License — see [`LICENSE`](./LICENSE).
