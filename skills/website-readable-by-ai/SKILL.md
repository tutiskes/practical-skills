---
name: website-readable-by-ai
description: Check whether AI assistants and AI search can open and understand a website, and list what to fix first. Use when someone asks why ChatGPT, Claude or Perplexity does not mention their business.
---

# Can AI read this website?

1. Fetch `https://boprofit.com/api/tools/check_ai_visibility?url=DOMAIN` (free, no key, about 20 checks in 10 minutes) or check by hand:
   - `/robots.txt` allows OAI-SearchBot, ChatGPT-User, GPTBot, ClaudeBot, Claude-User and PerplexityBot.
   - The home page answers 200 to those user agents. A firewall may block them even if robots.txt allows them.
   - The main text is in the HTML, not only drawn by JavaScript.
   - Title, description and one clear sentence about what the business does and where.
   - Organization or LocalBusiness JSON-LD with name, address and links to profiles.
2. Order the fixes: access first, then text, then structured data. `llms.txt` is optional and comes last.
3. Be honest: being readable does not make an assistant recommend a business. Reviews, mentions on other sites and real demand matter more.
