<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/llms-dot-txt/llms-txt/main/assets/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/llms-dot-txt/llms-txt/main/assets/logo.svg" alt="llms-dot-txt logo" width="88" height="88">
</picture>

## llms-dot-txt

**Generate, validate and parse llms.txt files**

Build an `llms.txt` from a website, a sitemap or a docs folder, check any site's `llms.txt`,<br>
and read the format in your own code. One tiny package, no dependencies.

**generate** · **validate** · **parse** · **check** · **llms-full.txt** · **CLI** · **no dependencies**

[GitHub](https://github.com/llms-dot-txt/llms-txt) · [npm](https://www.npmjs.com/package/llms-dot-txt) · 🌐 [aibotsdb.com](https://aibotsdb.com)

</div>

### 🧰 Projects

**[llms-txt](https://github.com/llms-dot-txt/llms-txt)**<br>
The llms.txt toolkit: generate `llms.txt` and `llms-full.txt` from a sitemap or Markdown docs, validate files with clear messages and line numbers, parse them into JSON, and check whether any website publishes one. CLI and library for Node.js, Deno, Bun, browsers and edge runtimes.

**[ai-bots-db](https://github.com/ai-bots-db/ai-bots-db)**<br>
The open database of AI crawlers & bots: who runs each one, its official IP ranges, and how to block it.

**[user-agents.txt](https://github.com/user-agents-txt/user-agents.txt)**<br>
Plain-text lists of bot user-agents by purpose: AI bots, search engines, SEO tools, monitoring and more.

### 🚀 Use it in one minute

| You want | Run |
|---|---|
| An `llms.txt` for your website | `npx llms-dot-txt generate example.com -o public/llms.txt` |
| An `llms.txt` from a docs folder | `npx llms-dot-txt generate ./docs --base-url https://example.com/docs --full` |
| Check a file before you publish it | `npx llms-dot-txt validate public/llms.txt` |
| See if a site has one | `npx llms-dot-txt check vercel.com` |
| Use it in JavaScript / TypeScript | `npm install llms-dot-txt` |

### 🤝 Contribute

Found an `llms.txt` the validator gets wrong, or a site the generator can't handle? [Report it](https://github.com/llms-dot-txt/llms-txt/issues/new?template=bug.yml). A URL is enough. Code and docs improvements are welcome too, see [CONTRIBUTING.md](https://github.com/llms-dot-txt/llms-txt/blob/main/CONTRIBUTING.md).

### 💖 Support

llms-dot-txt is free and always will be. ⭐ [Star the repo](https://github.com/llms-dot-txt/llms-txt) to follow updates, or [become a sponsor](https://aibotsdb.com/sponsors) to support the whole AI Bots DB family.

<sub>Code: MIT · Not affiliated with llmstxt.org or Answer.AI.</sub>
