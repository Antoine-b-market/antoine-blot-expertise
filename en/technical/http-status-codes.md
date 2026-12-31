---
title: "HTTP Codes and Website Redesigns: Getting Your Redirects Right"
description: "Learn how to handle server-side redirects during a website redesign without hurting your organic search rankings."
author: "Antoine Blot"
author_url: "https://www.antoine-blot.com/en/about/"
canonical_url: "https://expertise.antoine-blot.com/en/technical/http-status-codes/"
date: "2026-12-29"
date_modified: "2026-12-31"
lang: "en"
category: "Technical"
robots: "index, follow"
---

# HTTP Codes and Website Redesigns: Getting Your Redirects Right

By [Antoine Blot](https://www.antoine-blot.com/en/about/). Original article: <https://expertise.antoine-blot.com/en/technical/http-status-codes/>

> **Key Takeaway**
>
> Always use a permanent server-side redirect (301 or 308) whenever a page moves to a new address for good. For pages that disappear without a replacement, a 404 or 410 is the right response. Never redirect to the homepage by default.

If you're planning a redesign, you'll need to make decisions page by page. This guide will give you the ground rules to avoid losing traffic or misleading Google. If an error message brought you here, you'll understand what it's signalling and whether you need to act quickly.

## Choosing a Permanent Server-Side Redirect

A permanent server-side redirect is the preferred method when a page moves to a new address for good. Google is clear on this: use this type of redirect whenever possible so that both visitors and the search engine reach the right destination.[^1]

Both 301 and 308 codes signal that a page has permanently left its old address.[^1] The technical difference between the two is minor for most websites. In practice, 301 remains the most widely used and best understood by all crawlers.

The concrete impact on your visibility: a permanent redirect tells Google to display the new address in search results. A temporary redirect, on the other hand, keeps the old address in the index.[^1] If you're restructuring your website and you know the change is final, use a permanent redirect. If you're still undecided or testing a new structure, a temporary redirect is more honest with the search engine.

I recommend only setting a permanent redirect when you're certain you won't be reverting the change.[^1] Changing your mind afterwards only complicates things unnecessarily.

**Permanent vs. Temporary Redirect**

| Criteria | Permanent (301 / 308) | Temporary |
|---|---|---|
| Address shown in Google | New | Old |
| When to use | Confirmed permanent change | Testing or planned rollback |

**How to read this:** choose the column that matches your actual intent. For example, a product page moved with no plans to revert calls for a permanent redirect, not a temporary one.

Two special cases deserve attention.

During maintenance, a 503 code tells crawlers that the unavailability is temporary. That's the correct signal to send. However, a 503 that stretches over several days or weeks may eventually be interpreted as a permanent closure, which risks dropping the site from the index. Resolve the outage quickly.

For a deleted page, 404 and 410 are treated equivalently for indexing purposes. That said, a 410 generally prompts crawlers to revisit that address less frequently. If you know a page is gone for good, 410 is a cleaner signal.

## Handling Removed URLs Without Fake 404s

When a page disappears without an obvious replacement, the correct response is a 404 or 410. Returning errors for pages that no longer exist is part of normal web behaviour and does not penalize the ranking or indexation of the rest of your site.

A common mistake during redesigns: redirecting all old URLs to the homepage as a catch-all. This is a bad idea. Google treats these redirects as soft 404 errors, which confuses both visitors and the search engine.[^2] A visitor looking for a specific product page who lands on the homepage with no explanation won't find what they're looking for. Only redirect to another page if that page is a genuinely relevant alternative.

After a redesign, you may notice that your old URLs continue to appear in Google for some time, even after your new ones have been indexed. This isn't a bug. Google may occasionally continue to display an old URL if a query suggests the user recognizes or trusts it.[^1] This behaviour resolves gradually. No need to panic.

One final point, and this one is a matter of basic technical hygiene: returning a 200 status code, which means “success”, while displaying a message such as “content not found” is bad practice.[^2] The browser and the crawler believe the page works, when it has nothing to show. This hurts the user experience and skews your analysis. If the page does not exist, say so with the right code.

Want to know what's holding your site back? See how an SEO mandate works.

[Request an audit](https://www.antoine-blot.com/fr/consultant-seo/)

## Frequently Asked Questions

### What are the most common signals a server sends?

The 2xx (success), 3xx (redirection), 4xx (client-side error) and 5xx (server-side error) families cover almost every situation. A 200 means everything is fine. A 301 indicates a permanent move. A 404 reports a missing page. A 503 signals temporary unavailability.

### How can I tell whether a server outage is temporary or permanent?

The 503 code is designed to signal a temporary outage. If the server responds with this code, the outage is declared temporary. If the site no longer responds at all or returns persistent errors without a 503, it may be a more serious problem that requires a technician.

### Why does the platform show a general internal error with no details?

5xx errors indicate that the server could not process the request, without revealing the cause to the user. This is intended: technical details stay on the server side for security reasons. A host or developer can check the error logs to identify the real cause.

## References

[^1]: Google, “Redirects and Google Search”. https://developers.google.com/search/docs/crawling-indexing/301-redirects

[^2]: Google, “Troubleshoot Google Search Crawling Errors”. https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors
