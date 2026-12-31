---
title: "An AI Is Wrong About Your Business: How to Correct the Errors"
description: "Find out where false data about your business comes from and how to cut off its spread using search settings."
author: "Antoine Blot"
author_url: "https://www.antoine-blot.com/en/about/"
canonical_url: "https://expertise.antoine-blot.com/en/ai-engines/ai-wrong-about-your-business-correct-errors/"
date: "2026-12-29"
date_modified: "2026-12-31"
lang: "en"
category: "AI engines"
robots: "index, follow"
---

# An AI Is Wrong About Your Business: How to Correct the Errors

By [Antoine Blot](https://www.antoine-blot.com/en/about/). Original article: <https://expertise.antoine-blot.com/en/ai-engines/ai-wrong-about-your-business-correct-errors/>

> **Key Takeaway**
>
> The false information that AI systems spread about your business comes from sources Google doesn't surface prominently: forgotten directories, outdated pages, third-party blogs. Start by correcting those sources: controlling how crawlers access your site only affects your own pages.

A customer who reads that a shop has permanently closed won't call back. This page tells you where to act: on your Search Console settings, on the crawlers collecting your data, and on how you word your corrections.

## Where False Information About Your Business Comes From

AI systems don't just read the first page of Google results. Across three queries analysed from November 7 to 12, 2026, 262 of the 308 sites cited by AI systems in their responses were absent from the Google results recorded for those same queries. This figure doesn't mean those sites are invisible everywhere on Google, and it doesn't apply to every query. It does show that AI systems draw their facts from sources far beyond what you normally control.

In practice, a local directory profile you created ten years ago, a listing that's never been updated, a third-party blog post mentioning old pricing — these are the documents a model may summarize and present as current. Your official website, even if well-ranked, doesn't automatically override these sources in AI knowledge bases.

For a business whose name resembles a competitor's, the problem is the same: the competitor's content, more frequently cited, ends up associated with your name in generated responses.

## Excluding Your Content from Google's Generative Summaries

Google Search Console offers an exclusion option. It lets you exclude your site's links and content from generative AI features without losing your position in classic search results.[^1] I don't recommend it for correcting an error that comes from elsewhere, such as a false closure status, an invented price or an incorrect address: it removes your accurate version from the responses, while the directories and third-party sites that got it wrong can still be used as sources. Correct those sources first, and keep the exclusion for cases where you don't want your own pages to feed these responses.

Google also indicates the presence of a feedback link beneath its generated responses to flag inaccurate attribution. I use the word "flag" deliberately: no form rewrites a response on demand. What you control is the material the model can reach — your own pages, Wikidata or Wikipedia entries open to editing, and coverage by credible third-party sources.

## Managing Crawler Access to Limit Training

Blocking ClaudeBot in your robots.txt file signals to Anthropic that your future content should be excluded from its training data.[^2] But there are two distinct crawlers at Anthropic, and this is a point I regularly see overlooked.

**Anthropic Crawlers to Distinguish**

| Criterion | ClaudeBot | Claude-SearchBot |
|---|---|---|
| Role | Model training | Indexing for live searches |
| Effect of blocking | Excludes your future content from training | May reduce the accuracy and visibility of your data in users' search results |

**How to read this:** each row describes what the crawler does and what you lose by blocking it. For example, blocking ClaudeBot protects your future content from training, but blocking Claude-SearchBot may also reduce the AI's access to your up-to-date information at the time of a query.[^2]

Blocking both crawlers simultaneously removes your incorrect data from training while making your corrections invisible to live users. I recommend weighing both effects before acting.

One final point — and this one is a concrete trap. Publishing a rebuttal whose title repeats the false claim word for word, for example "No, we are not closed," gives retrieval systems exactly the string they will associate with your name. The association you want to erase is instead reinforced. Write content that positively states your current situation instead, without repeating the error.

Would you like to be cited by ChatGPT and other AI systems? See how I work.

[Learn more about GEO](https://www.antoine-blot.com/en/services/geo/)

## Frequently Asked Questions

### Which public sources should be updated first to refresh an AI's memory?

Start with Wikidata and Wikipedia entries, as they are frequently used as references by models. Then claim updates on the major directories where your listing is incorrect. Your official website serves as reinforcement, not a replacement.

### How do I separate my business from a similarly named company in generated responses?

Strengthen the signals that distinguish you: a Wikidata identifier specific to your business, consistent mentions of your address and industry across third-party sources. The goal is to create enough unique attributes so the model no longer confuses the two entities.

### How long does it take for an AI model to incorporate corrections found on the web?

Fixed-training models only incorporate corrections at the next training cycle, which can take several months. Live search systems may reflect your changes more quickly, depending on how frequently they crawl.

### Is there a complaint form to report defamatory content to AI developers?

No, not in the sense of a form that modifies a response on demand. Google offers a feedback link beneath its generated responses. For other systems, contact options are limited to publishers' support pages, with no guarantee of a quick correction.

### Why do AI systems make things up instead of saying they don't know?

Models generate the most probable continuation of a text, without distinguishing what they know with certainty from what they infer. When available sources are contradictory or incomplete, the model fills in the gaps rather than flagging them.

## References

[^1]: Google Developers, « Control How Your Content Is Used for Generative AI ». https://developers.google.com/search/docs/fundamentals/gen-ai-controls

[^2]: Anthropic, « Does Anthropic crawl data from the web and how can site owners block the crawler ». https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
