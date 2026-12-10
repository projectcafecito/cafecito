---
title: "Launching Beans"
description: "Beans Search API brings current public information into applications through general discovery, focused retrieval, structured results, REST, and MCP."
publishedAt: 2026-04-08
type: announcement
tags: ["beans", "api", "mcp", "news", "agents"]
---

Hey gang, I am back with some fresh shit. But first, it is my pleasure to introduce Project Cafecito's second product: Beans.

Beans, like coffee beans, helps get things moving. It is our search and data discovery engine for applications that need current public information. Like everything these days, it comes with an MCP server for AI agents. It is currently in beta and therefore considers every bug a feature.

All Cafecito products are currently available as free tier. When paid services are introduced, applicable pricing, billing, renewal, cancellation, refund, tax, and additional contract terms will be presented before purchase.

Create an API key and start sipping for free.

![Beans API & MCP banner](/images/beans-banner.png)

Beans helps applications discover source material, focus on relevant content, consume structured results, and keep current with ongoing feeds. News and blogs are useful starting points alongside press releases, legal material, and other public information.

## Features

The stuff that actually matters:

- Search and discovery: Find current source material for an application question, research assistant, or agent workflow. Semantic matching is fuzzy, and results can be incomplete or irrelevant.
- Focused retrieval: Use supported content and metadata filters to narrow material. General-search hints and feed filters vary by route; check the API reference for the controls you need.
- Enriched tags and sentiment analysis: Selected records can include automated categories, sentiments, and named entities. Treat these fields as context, not verified facts.
- Story propagation mapping: See how different sources are publishing the same news. This one took some work and is still getting tuned.
- Social media observations and trend context: Selected records may include available external observations. They do not establish accuracy, popularity, or completeness.
- Source coverage: Cafecito uses a changing catalog of public-information and publicly available sources/outlets. Source availability and update timing vary, and inclusion does not imply endorsement or unrestricted content rights.

**Coverage note — September 21, 2026:** Cafecito no longer uses a fixed source-count claim in public materials. Any future quantitative coverage claim requires a dated, reproducible measurement using the published claim definition.

## Who Is This For?

If you're building:

- Monitoring features that refresh a company, sector, or topic view.
- Research assistants that retrieve current source material and preserve citations.
- Applications, scheduled services, and agents that call retrieval as part of a workflow.
- A daily newsletter on a specific topic, person, place, or company.
- Tools for tracking product launches from different tech startups and how to use them.
- News trend intelligence dashboards.
- A news app to take over the world.
- Anything that lives and dies by "what's happening today."

Then Beans may be a useful starting point for your workflow.

## Why We Built It

Collecting and enriching public information at scale gets complicated fast when an application needs current, searchable source material.

I got tired of:

- Maintaining broad, changing source coverage.
- Dealing with availability changes, incomplete records, and inconsistent metadata.
- Clickbait that had nothing to do with the content.
- Vector DBs choking on burst loads.
- Having zero idea what is trending globally.

So we built Beans Search API. Search for a specific task, use supported filters for focused retrieval, and poll latest feeds to keep a view current. REST and MCP let you call it from the application or workflow you already have.

## How We Built It

Under the hood, public-information collection and enrichment systems organize source material, add useful metadata, and make available results searchable through the API and MCP service.

Theoretically, it is a simple system. Building the first prototype was a cakewalk. But building cost-efficient production-scale infrastructure is hard. When that infrastructure has to maintain reliability through my stress testing, it starts sweating from places where the sun does not shine.

That is why it took a while to release the API. In the coming days, I will publish a series of blogs on how I keep the infrastructure duct-taped together.

## So... What Now?

Fire up that app or agent with Beans. It is currently available as free tier.

There are some obvious bugs that I am still pruning out. I would love to hear from you.

- Drop a comment.
- File a bug.
- Request a new feature.
- Stress test it because you feel like it.
- Just yell at me. I read every single reply. Yes, even the mean ones.

[Try it here](https://cafecito.tech/beans).

Happy building. And may your vectors always stay dense.
