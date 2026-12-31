---
title: "How AI Systems Choose Their Sources: Crawler Bots Explained"
description: "Understand the distinction between search crawlers and training crawlers to open your pages to generative AI responses."
author: "Antoine Blot"
author_url: "https://www.antoine-blot.com/en/about/"
canonical_url: "https://expertise.antoine-blot.com/en/ai-engines/openai-oai-searchbot-live-web-search/"
date: "2026-12-28"
date_modified: "2026-12-31"
lang: "en"
category: "AI engines"
robots: "index, follow"
---

# How AI Systems Choose Their Sources: Crawler Bots Explained

By [Antoine Blot](https://www.antoine-blot.com/en/about/). Original article: <https://expertise.antoine-blot.com/en/ai-engines/openai-oai-searchbot-live-web-search/>

> **Key Takeaway**
>
> You can allow a bot to cite you in real time while blocking the one that trains on your content. These two types of access are independent — at OpenAI as well as Anthropic — and are configured in your robots.txt file.

Here is what you will be able to do after reading this: choose which crawlers to allow based on your objective, and understand why disabling the wrong agent makes you invisible at the exact moment a user asks a question.

## Allowing Search Without Surrendering Your Content to OpenAI

OpenAI uses two distinct bots: **GPTBot** for training its models, and **OAI-SearchBot** for live web search. You can block one without touching the other. [^1]

In practice: if you want to appear in ChatGPT responses when a user asks a question, allow OAI-SearchBot. If you do not want your content used to train future versions of the model, block GPTBot. Both settings coexist without conflict. [^1]

This configuration suits the vast majority of editorial and professional content websites. Surrendering your content for training is a strategic decision — not a mandatory step to be visible.

Allow about a day after your update: it can take approximately 24 hours for OpenAI's systems to pick up the change for search results. [^1]

One point not to miss: Google deliberately ignores LLMS.txt files and any similar markup. [^3] Their presence has no effect on your visibility in AI Overviews or anywhere else on Google. Do not waste time creating them for this search engine.

**Crawlers by Provider and Use Case**

| Provider | Bot | Use |
|---|---|---|
| OpenAI | GPTBot | Model training |
| OpenAI | OAI-SearchBot | Live web search |
| Anthropic | ClaudeBot | Model training |
| Anthropic | Claude-SearchBot | Indexing for search |
| Anthropic | Claude-User | Responding to a user query |

**How to read this:** each row is an independent agent. Blocking GPTBot does not prevent OAI-SearchBot from functioning. For example, “OpenAI / OAI-SearchBot / Live web search” means that this agent alone determines whether your page appears in a ChatGPT response based on a real-time search.

## Telling Anthropic's Three Agents Apart to Stay Visible

Anthropic splits its uses across three clearly named agents. [^2] This level of detail is useful: you can allow indexing without allowing training.

The most critical agent is **Claude-User**. It retrieves your content at the exact moment a user asks a question. Blocking it can reduce your visibility in user-directed web search. [^2]

<div data-html-embed="Schéma : Que voulez-vous autoriser à Claude ?" class="html-embed"><div class="schema"><p>What do you want to allow Claude to do?</p><ul> <li>Allow live answers to questions?</li> <li>Yes: Allow Claude-User</li> <li>No: Block Claude-User (you disappear from live answers)</li> <li>Allow model training?</li> <li>Yes: Allow ClaudeBot</li> <li>No: Block ClaudeBot, keep Claude-SearchBot and Claude-User active</li> </ul><p class="reading"><strong>How to read this:</strong> start from your main objective. For example, “Allow live answers to questions / Yes” leads straight to the robots.txt line to add for Claude-User.</p></div></div>

To go further on how this visibility fits into a complete strategy, see my [GEO consulting services in Montréal: getting cited by ChatGPT](https://www.antoine-blot.com/fr/consultant-seo/geo/).

Would you like to be cited by ChatGPT and other AI systems? See how I work.

[Learn more about GEO](https://www.antoine-blot.com/fr/consultant-seo/geo/)

## Frequently Asked Questions

### Why are some sites cited in responses while other well-known ones are ignored?

Being well known is not enough. A site can be well known and still invisible if its access rules block live search agents, or if its pages are not accessible at the time of the query.

### How do I know if my brand is already cited in AI-generated conversations?

Ask the tools directly: ChatGPT, Claude, Perplexity. Test phrasings close to what your clients search for. Note whether your name appears, in what context, and which source is cited.

### How can I appear when someone asks for an expert recommendation in my city?

The first condition is technical: live search agents must be able to access your pages. The second is editorial: your content must explicitly name your field and your geographic area.

## References

[^1]: OpenAI, “OpenAI bots”. https://developers.openai.com/api/docs/bots

[^2]: Anthropic, “Does Anthropic crawl data from the web and how can site owners block the crawler”. https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler

[^3]: Google, “Google's Guide to Optimizing for Generative AI Features on Google Search”. https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
