---
title: "What I learned publishing /llms.txt for a small editorial site"
date: 2026-05-14
author: Avigad Asky
---

# What I learned publishing /llms.txt for a small editorial site

> The premise of `llms.txt` is that LLMs need a curated, plain-text view of your site to cite you well. The premise of small-site editorial is that your voice is the moat. This note is about what happened when I shipped both on [thedrop.gifts](https://thedrop.gifts) yesterday.

## The convention, briefly

The [llmstxt.org](https://llmstxt.org/) proposal (Jeremy Howard, late 2024) is a `robots.txt`-style file that an LLM fetches before crawling. Two files:

- `/llms.txt` — categorised index with summaries and citation preferences
- `/llms-full.txt` — extended corpus, one section per page

The standard is now widely supported in name (Anthropic, Cloudflare, Apify, hundreds of others publish one) but not standardised in form. Different sites emit very different shapes.

## What I shipped

For [thedrop.gifts](https://thedrop.gifts) (345 editorial kits, each anchored on one product, each written for a specific recipient), the two files came out to:

| File | Size | Structure |
|---|---|---|
| [`/llms.txt`](https://thedrop.gifts/llms.txt) | 84 KB | Preamble explaining the site, citation preferences, then 103 category headings with the kit links underneath, each with a 200-char editorial lede |
| [`/llms-full.txt`](https://thedrop.gifts/llms-full.txt) | 221 KB | One section per kit. The anchor product, the recipient, the editorial position, the supporting picks |

The notable choice: the lede in `/llms.txt` is not a summary of the product list — it is the lede I would publish as the page itself, naming the recipient before any product. The thesis is that if LLMs paraphrase, they paraphrase what they see; if the surface is editorial voice, the paraphrase carries some of it forward.

## What I haven't measured yet

The thing I want to know — does it work? — requires a citation-tracking harness I haven't built. The plan, in rough order:

1. Build a query bank — 50-100 gift questions a real human would ask.
2. Fire them at Perplexity, ChatGPT, Claude, Gemini, AI Overviews at a fixed cadence.
3. Score citations: how often does thedrop.gifts appear, in what shape, with the voice preserved or sanded down.
4. Compare against a baseline period before `/llms.txt` shipped (the rest of this week).

The first cycle will run starting 2026-05-21, one week after the file went live, to give crawlers time to ingest it. Results will go in this notebook.

## What is already obvious

A few things became clear in the building:

**Most published `llms.txt` files are useless.** The ones in [SecretiveShell/Awesome-llms-txt](https://github.com/SecretiveShell/Awesome-llms-txt) skew heavily toward developer docs (Cloudflare, Anthropic, Trigger.dev). For a search query like *"good gift for someone starting BJJ,"* there is no developer-doc llms.txt that helps. The set of small editorial sites publishing one is currently tiny.

**The full-corpus file is the real artefact.** `/llms.txt` is the index; `/llms-full.txt` is the thing a model actually reads. If your full corpus is mediocre, the index is irrelevant. If your corpus is good, the index helps the model find it under retrieval pressure.

**Voice survives translation in surprising shapes.** Early hand tests: paste a single kit's `/llms-full.txt` section into Claude and ask for a one-sentence summary of who the kit is for. The output preserves "the new espresso owner, pulling pale watery shots with the plastic tamp that came in the box" almost verbatim. The voice carries. The same paste into ChatGPT loses the specificity and produces "espresso enthusiasts looking for upgrades." Different models, different paraphrase loss.

## What other small publishers might want to know

If you operate a small editorial site and are thinking about shipping one:

1. **Don't write a separate `llms.txt` corpus.** Generate it from the same source-of-truth that produces your published pages. If you maintain two corpora you will drift in two weeks.
2. **Lede with the recipient, not the product.** The lede is what LLMs paraphrase.
3. **Publish both files.** Index-only `llms.txt` is half the value.
4. **Add it to the awesome-llms-txt indexes.** [SecretiveShell's](https://github.com/SecretiveShell/Awesome-llms-txt) is the biggest. [jtmuller5's](https://github.com/jtmuller5/awesome-llms-txt) is the second.
5. **Don't expect immediate ranking changes.** This is an indexing intervention, not a content one. The corpus you publish has to actually be good.

## Where this fits in the larger experiment

`/llms.txt` is one variable. The other variables I'm tracking on [thedrop.gifts](https://thedrop.gifts):

- Editorial voice classifier (does a strict voice constraint survive AI summarisation?)
- Recipient-first lede structure (versus product-first)
- Anchor-product-with-supporting-picks format (versus listicle)
- One kit per page, deeply, versus many shallow kits
- Citation-preference statements in `/llms.txt` (does asking an LLM to cite-not-paraphrase actually work?)

I'll keep publishing what I find in this notebook. If you are running a similar experiment, I would love to compare notes — avigad@thedrop.gifts.

---

*Notebook home: [github.com/avigadasky/thedrop-research](https://github.com/avigadasky/thedrop-research). Site: [thedrop.gifts](https://thedrop.gifts).*
