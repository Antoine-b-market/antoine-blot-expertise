---
title: "Updating an Old Article: Sorting by Gain and Effort"
description: "Learn how to select pages to rework based on effort and expected gain, then actively signal your changes to Google."
author: "Antoine Blot"
author_url: "https://www.antoine-blot.com/en/about/"
canonical_url: "https://expertise.antoine-blot.com/en/content/update-old-article/"
date: "2026-12-30"
date_modified: "2026-12-31"
lang: "en"
category: "Content"
robots: "index, follow"
---

# Updating an Old Article: Sorting by Gain and Effort

By [Antoine Blot](https://www.antoine-blot.com/en/about/). Original article: <https://expertise.antoine-blot.com/en/content/update-old-article/>

> **Key Takeaway**
>
> Start with a written diagnostic that ranks your pages by required effort and expected gain. Articles with declining traffic are top priorities — provided their search intent hasn't shifted so much that creating a new page would be faster.

In the next few minutes, you'll learn how to audit your underperforming pages, read your Search Console data correctly, and actively notify search engines of your changes rather than waiting passively.

## Building a Written Diagnostic Based on Effort and Gain

The right decision is made in writing before you touch a single line. I recommend drawing up a table of target queries and planned work, with two simple columns: estimated effort and expected gain. This framework prevents you from spending hours on an article that will bring in few additional visits per month.

The question “revise or start over?” is settled with the same grid.

**Revise or start over**

| Criterion | Revise the existing page | Create a new article |
|---|---|---|
| Page authority | Kept | Has to be built |
| Working time | Lower if the structure holds | Higher |
| Search intent | Unchanged or slightly shifted | Very different from the original |
| Risk | Low | Possible cannibalization |

**How to read this:** each row compares the two options on one deciding criterion. For example, if the search intent has changed a lot, the “create a new article” column becomes the option to choose.

A page that already has inbound links and accumulated authority is worth reworking, even if the text has aged. Starting over means giving up that asset. I advise against it unless the original angle no longer fits what people are searching for today.

## Spotting the Real Traffic Hidden in Search Console

Search Console tables don't show everything. Queries made by fewer than a few dozen people over two to three months are anonymized and don't appear in the data[^1]. An article can keep drawing active long-tail traffic without you seeing it.

This matters during the diagnostic: before concluding that a page no longer attracts anything, check the total number of clicks over the period, not just the list of visible queries. If the total is still significant despite a short list, dozens of niche searches are still feeding your traffic without showing up.

## Stating the Exact Date and Requesting a Recrawl

### Check the intent before changing anything

An update starts with a check of the search intent. If that intent has shifted since the original publication, the format or angle of the text may no longer match what people expect, and no amount of rewriting will change the ranking. I identify this cause first, before touching the content: it is often what explains the drop, not the age of the text.

### Submit the URL after the update

Once the page has been edited and you have checked that it is accessible, you can ask Google to recrawl the URL through the URL Inspection tool in Search Console[^2]. This is an active step: you prompt Google to pick up the update instead of waiting for the next crawl.

Google says that several days can pass between publication and the actual crawl[^2]. Allow for that delay before judging whether the revision had an effect.

### Specify the time zone in the modified date

If you include a modified date in your metadata or structured data, specify the time zone. Without it, Google defaults to the time zone used by Googlebot[^2].

<div data-html-embed="Schéma : Notifying search engines of an update" class="html-embed"><figure class="schema"><figcaption>Notifying search engines of an update</figcaption><svg class="schema-wide" viewBox="0 0 740 197" role="img" aria-labelledby="schema-1-wide" font-family="Inter,'Helvetica Neue',Arial,sans-serif"><title id="schema-1-wide">Steps: Notifying search engines of an update</title><rect width="740" height="197" rx="12" fill="#f7f5f2"/><rect x="14.0" y="30.0" width="158.5" height="153.2" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="28.0" y="73.2">Check</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="28.0" y="98.9">The search intent</tspan><tspan x="28.0" y="117.8">still matches</tspan><tspan x="28.0" y="136.7">the page.</tspan></text><circle cx="43.0" cy="30.0" r="15" fill="#b34700"/><text x="43.0" y="35.0" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">1</text><rect x="198.5" y="30.0" width="158.5" height="153.2" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="212.5" y="73.2">Edit</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="212.5" y="98.9">The content is</tspan><tspan x="212.5" y="117.8">revised and the</tspan><tspan x="212.5" y="136.7">page stays</tspan><tspan x="212.5" y="155.6">accessible.</tspan></text><circle cx="227.5" cy="30.0" r="15" fill="#b34700"/><text x="227.5" y="35.0" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">2</text><path d="M175.5 106.6H189.5" fill="none" stroke="#625d57" stroke-width="2"/><path d="M0 0L-9 -5V5Z" transform="translate(195.5 106.6) rotate(0.0)" fill="#625d57"/><rect x="383.0" y="30.0" width="158.5" height="153.2" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="397.0" y="73.2">Date</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="397.0" y="98.9">The modified date</tspan><tspan x="397.0" y="117.8">includes the</tspan><tspan x="397.0" y="136.7">time zone.</tspan></text><circle cx="412.0" cy="30.0" r="15" fill="#b34700"/><text x="412.0" y="35.0" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">3</text><path d="M360.0 106.6H374.0" fill="none" stroke="#625d57" stroke-width="2"/><path d="M0 0L-9 -5V5Z" transform="translate(380.0 106.6) rotate(0.0)" fill="#625d57"/><rect x="567.5" y="30.0" width="158.5" height="153.2" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="581.5" y="73.2">Submit</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="581.5" y="98.9">The URL is sent</tspan><tspan x="581.5" y="117.8">through the URL</tspan><tspan x="581.5" y="136.7">Inspection tool.</tspan></text><circle cx="596.5" cy="30.0" r="15" fill="#b34700"/><text x="596.5" y="35.0" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">4</text><path d="M544.5 106.6H558.5" fill="none" stroke="#625d57" stroke-width="2"/><path d="M0 0L-9 -5V5Z" transform="translate(564.5 106.6) rotate(0.0)" fill="#625d57"/></svg><svg class="schema-narrow" viewBox="0 0 358 464" role="img" aria-labelledby="schema-1-narrow" font-family="Inter,'Helvetica Neue',Arial,sans-serif"><title id="schema-1-narrow">Steps: Notifying search engines of an update</title><rect width="358" height="464" rx="12" fill="#f7f5f2"/><path d="M192.0 103.4V123.4" fill="none" stroke="#cfcac2" stroke-width="2"/><path d="M0 0L-9 -5V5Z" transform="translate(192.0 127.4) rotate(90.0)" fill="#625d57"/><path d="M192.0 218.8V238.8" fill="none" stroke="#cfcac2" stroke-width="2"/><path d="M0 0L-9 -5V5Z" transform="translate(192.0 242.8) rotate(90.0)" fill="#625d57"/><path d="M192.0 334.2V354.2" fill="none" stroke="#cfcac2" stroke-width="2"/><path d="M0 0L-9 -5V5Z" transform="translate(192.0 358.2) rotate(90.0)" fill="#625d57"/><rect x="40.0" y="14.0" width="304.0" height="89.4" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="64.0" y="42.2">Check</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="64.0" y="65.9">The search intent still matches</tspan><tspan x="64.0" y="84.8">the page.</tspan></text><rect x="40.0" y="129.4" width="304.0" height="89.4" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="64.0" y="157.6">Edit</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="64.0" y="181.3">The content is revised and the page</tspan><tspan x="64.0" y="200.2">stays accessible.</tspan></text><rect x="40.0" y="244.8" width="304.0" height="89.4" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="64.0" y="273.0">Date</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="64.0" y="296.7">The modified date includes the</tspan><tspan x="64.0" y="315.6">time zone.</tspan></text><rect x="40.0" y="360.2" width="304.0" height="89.4" rx="10" fill="#ffffff" stroke="#cfcac2"/><text font-size="16" fill="#2c2a27" text-anchor="start" font-weight="700"><tspan x="64.0" y="388.4">Submit</tspan></text><text font-size="14" fill="#625d57" text-anchor="start"><tspan x="64.0" y="412.1">The URL is sent through the</tspan><tspan x="64.0" y="431.0">URL Inspection tool.</tspan></text><circle cx="40.0" cy="58.7" r="15" fill="#b34700"/><text x="40.0" y="63.7" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">1</text><circle cx="40.0" cy="174.1" r="15" fill="#b34700"/><text x="40.0" y="179.1" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">2</text><circle cx="40.0" cy="289.5" r="15" fill="#b34700"/><text x="40.0" y="294.5" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">3</text><circle cx="40.0" cy="404.9" r="15" fill="#b34700"/><text x="40.0" y="409.9" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">4</text></svg><p class="reading"><strong>How to read this:</strong> each step depends on the one before it. For example, submitting the URL before checking the intent speeds up the indexing of a page that may no longer answer the right questions.</p><details><summary>Read this diagram as text</summary><ol> <li>Check: the search intent still matches the page.</li> <li>Edit: the content is revised and the page stays accessible.</li> <li>Date: the modified date includes the time zone.</li> <li>Submit: the URL is sent through the URL Inspection tool.</li> </ol></details></figure></div>

## Measuring What Structured Data Really Does

Structured data helps Google understand your content, but implementing it correctly does not guarantee that rich results will appear in search results[^2]. Google says so itself: displaying these features remains at its discretion.

I point this out because some sources claim that Schema.org directly improves how a page is presented in the results. It is possible, not certain. Add structured data for what it is: an additional signal, not a visual guarantee.

Want to know what's holding your site back? See how an SEO mandate works.

[Request an audit](https://www.antoine-blot.com/fr/consultant-seo/)

## Frequently Asked Questions

### What should be changed in the text to regain search rankings?

Start with the search intent: if it has shifted, the format or angle must change first. Then update outdated information, strengthen sections that are too thin, and check that the structure answers the questions people ask today on the subject.

### What should you do with obsolete articles nobody is interested in anymore?

Put them in your effort and gain table. If the topic no longer has any search volume and the page has no useful inbound links, redirecting or deleting it may be the right answer. If some potential remains, even a little, rework it before deciding.

### Should you explicitly tell readers that the text has been updated?

Showing a visible update date is useful to the reader and sends a freshness signal. It is not mandatory, but on a topic where timeliness matters, a reader who sees a recent date will give your content more credit than a text with no indication of time.

## References

[^1]: Google, “A deep dive into Search Console performance data filtering”. https://developers.google.com/search/blog/2022/10/performance-data-deep-dive

[^2]: Google, “Learn About Article Schema Markup”. https://developers.google.com/search/docs/appearance/structured-data/article
