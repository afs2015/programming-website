Title: Is llms.txt Useful?
Date: 2026-12-24
Tags: AI, Django
Slug: llms-txt
Summary: Who llms.txt helps, and who it doesn't.

Recently I've been working on a redesign of [my small business's](https://bostonlindyhop.com/) Django website. As part of the redesign I asked my community of students for feedback on the redesign's first pass. One student gave some useful feedback about adding more photos and student testimonials. Their last suggestion was to add a `llms.txt` file to the website.

I heard a year ago that `llms.txt` was an option to help LLMs navigate a website, but it was a new proposal and hasn't been widely adopted. I was curious whether that was still the case or if the landscape has changed, since everything AI related is changing so quickly recently.

If you aren't familiar with what an `llms.txt` file is, it's a proposal created by Jeremy Howard in September of 2024. It's a standardized document that should ideally live at your project root (or any path within it) so agents can use your website. As part of the proposal they also recommend creating markdown versions of any pages an agent may need. If you'd like to read Jeremy's entire proposal, you [can see it here](https://llmstxt.org/).

From Jeremy's website, the social proof of why you should adopt one is as follows:

> [...] thousands of sites publish an `llms.txt` file, documentation platforms generate one automatically, and Chrome's Lighthouse audits sites for one as part of its agentic browsing checks. The AI labs themselves publish `llms.txt` files for their own developer docs: OpenAI, Anthropic, and Gemini. The Changes page describes what changed since v1, and why."

According to NerdyData [26,877 websites currently use](https://www.nerdydata.com/reports/llms.txt/b012b7e8-c50d-45e3-8719-0d72f097c3db) an `llms.txt` file as of Dec. 24, 2026. That's a small fraction of the millions of websites out there.

Interestingly, when I asked Claude and ChatGPT, "Is it worth it to add `llms.txt` to a website?" I got two different answers:

**Claude** (Opus 5.6, Medium effort)

> For most websites, no. It won't hurt, but there's little evidence that it gets you cited or ranked by AI tools. The main exception is a site with developer docs or an API.

**ChatGPT** (Sol, High effort)

> Yes, but I would consider `llms.txt` a low-priority, low-effort enhancement rather than an essential part of your SEO or GEO strategy.
>
> As of December 2026, there is no established evidence that adding one improves your rankings or makes ChatGPT more likely to recommend your website.

My take-away sifting through the `llms.txt` proposal and reading through multiple articles on this same topic is it's not really worth adding to my small website design primarily for humans doing dance for where it is in December 2026. It would say is true for any small to medium sized non-technical websites.

However, if you are hosting a website focused around developer docs or an API with decent usage it's a low-effort thing to add that potentially could help out.
