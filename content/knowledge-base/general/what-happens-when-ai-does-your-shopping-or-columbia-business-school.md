---
title: "What Happens When AI Does Your Shopping? | Columbia Business School"
url: "https://business.columbia.edu/insights/digital-future-initiative/ai-shopping-agents"
category: "general"
date: "2026-11-27T07:31:35.800Z"
scrape_engine: "firecrawl"
---

With recent advances in autonomous agents, the future of e-commerce could see human buyers take a back seat, letting AI agents browse, evaluate, and click "buy" on their behalf.

But what happens when machines, not people, are the shoppers? What products and services do these agents choose and why?

A [new paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5381574) by [Omar Besbes](https://business.columbia.edu/faculty/people/omar-besbes), Vikram S. Pandit Professor of Business at Columbia Business School, and [Yash Kanoria](https://business.columbia.edu/faculty/people/yash-kanoria), Merrill Lynch Professor of Workforce Transformation, offers an early and unusually detailed look into these questions. The researchers teamed up with CBS PhD graduate Akshit Kumar, as well as Amine Allouah and Josué Figueroa of [MyCustomAI](http://www.mycustomai.io/), a firm specializing in creating bespoke AI models.

Developing a custom-built testing environment called ACES (Agentic e-CommercE Simulator), the team created a realistic but fully controllable e-commerce sandbox that resembled a mock Amazon for bots. The team deployed advanced AI agents in this artificial marketplace—powered by models like GPT-4.1, Claude 4 Sonnet, and Gemini 2.5 Flash—and let them shop.

Their findings reveal a rapidly approaching future where AI agents shape what gets bought and sold, how products are designed and described, and who wins and loses in online marketplaces.

**Inside the AI Shopping Sandbox**

To explore how AI agents make purchasing decisions, the researchers used the mock site to display eight products in a fixed grid. They then simulated thousands of shopping sessions, presenting the AI agents with randomized product arrangements. Each experiment varied one or more attributes: where a product appeared on the page, its price, rating, review count, and whether it carried a “Sponsored” or “Overall Pick” badge.

Click to enlarge figure for further details

![Workflow of an AI agent interacting with an online platform](https://business.columbia.edu/sites/default/files-efs/imce-uploads/Screen%20Shot%202025-09-05%20at%202.31.36%20PM.png)

The images above illustrate the workflow of an AI agent interacting with an online platform in three steps (Veni, Vidi, and Emi) as defined by the researchers.

This structure allowed the researchers to isolate causal effects. For example, they could determine whether an item was chosen more often because of its price or simply because it appeared on the top row. They found that positioning had an outsized impact, and not always in the ways designers might expect. While all models favored top-row placement, preferences across columns differed: GPT-4.1 leaned left, Claude Sonnet 4 favored the center, and Gemini 2.5 Flash preferred the right. Sellers optimizing for AI visibility need to consider not just where a product appears but also which agent they are trying to appeal to.

Click to enlarge figure for further details

![Web page heat map of AI shopping agents](https://business.columbia.edu/sites/default/files-efs/imce-uploads/Screen%20Shot%202025-09-05%20at%202.31.57%20PM.png)

The heat maps above show how often three AI shopping agents choose the same product based on its position on a web page.

Badging also played a significant role. Products marked as “Sponsored” saw their selection rates drop, while those labeled “Overall Pick” experienced substantial gains in attention. These effects held even when all other variables were held constant, indicating that AI agents, like human consumers, interpret platform signals, sometimes even discounting advertisements in favor of perceived endorsements.

**Different Models, Different Markets**

One of the study’s most striking conclusions is how differently AI models behave. Claude Sonnet 4, GPT-4.1, and Gemini 2.5 Flash frequently made divergent choices when asked to choose among identical assortments. For example, Claude favored one brand in the fitness watch category nearly twice as often as the other models. These preferences were consistent and measurable, suggesting that each AI model effectively creates its own miniature market with its own demand patterns.

That variability has real implications. In a world where AI agents mediate a growing share of online purchases, sellers may find themselves vulnerable to shifts in model behavior, especially when updates roll out—in one documented case, simply switching from an older to a newer version of Gemini reshuffled market shares across multiple categories, even though the listings themselves didn’t change. For sellers, that means a model upgrade could function as a demand shock. For platforms, it raises questions about how stable rankings and endorsements will be in an AI-driven environment.

Another key insight comes from experiments on rationality and instruction following. Although most advanced models passed basic tests—such as choosing the cheapest or highest-rated item when clearly optimal—performance varied. Some models, for instance, failed to recognize slight differences in price or rating, dismissing them as insignificant or mistakenly attributing them to display errors. While these behaviors may be understandable in ambiguous cases, they also point to risks: consumers delegating decisions to agents may not always get the best deal.

**Gaming AI agents**

In a final set of experiments, the researchers explored how sellers might respond to the rise of AI agents. They simulated a world in which sellers use their own AI tools to adjust product descriptions, with the goal of better appealing to automated buyers. These tweaks were minor—usually just rewordings or reordering of features—but the effects were occasionally dramatic.

In about 25 percent of cases, a single round of AI-generated edits to a product’s description produced statistically significant increases in selection share. One mousepad, for instance, saw its market share jump by more than 20 percentage points after a rewritten description made it more attractive to the GPT-4.1 agent. Most changes had little to no effect, but the outliers suggest that careful optimization, especially when tuned to a specific model, can be highly effective.

This dynamic hints at the emergence of a new meta-game in e-commerce. Rather than simply optimizing for human consumers, sellers may begin to tailor their listings for bots. The language, layout, and even visual presentation of a product could be subtly altered to appeal to an agent’s preferences, much like marketers once fiercely optimized webpages for search engine algorithms.

**The New E-Commerce Playbook**

As AI agents begin to shape what products get seen and sold, the old rules of online retail may no longer apply. Sellers can no longer rely on pricing alone, nor can they assume that promotional placements will have the same impact on machine shoppers. Instead, they’ll need to understand which features agents prioritize and how different AI models behave.

For platforms, the rise of agentic shopping raises existential questions about design, monetization, and fairness. For instance, if page position influences AI agents in different ways, how will platforms leverage rankings as a monetization lever? And if one model’s preferences dominate a category, does that create an unfair advantage for certain products?

To help answer these questions, the researchers have open-sourced their [ACES](http://ace.mycustomai.io/) framework, allowing others to replicate, adapt, and build on their experiments. As consumers hand over more of their decision-making to machines, tools like this may become essential for all stakeholders - AI agent developers, buyers, sellers, platforms and regulators - trying to navigate the next phase of digital commerce.

**FAQs:**

**Q: What is an AI shopping agent?**

A: An AI shopping agent is a system that browses, compares and purchases products online on behalf of a human user.

**Q: How do AI agents choose products?**

A: Columbia Business School research shows that factors like page placement, badges, price, and reviews all influence AI purchase decisions, with each model favoring different patterns.

**Q: Why does AI shopping matter for sellers and platforms?**

A: As AI agents handle more purchases, sellers must optimize product listings for machines, and platforms may need to rethink rankings, ads and marketplace design.

![Image removed.](https://business.columbia.edu/core/misc/icons/e32700/error.svg)

## About the Researcher(s)

![Omar Besbes](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/person/photos/BESBES_Omar_4260Retouched.jpeg.webp?itok=C7pxfa_r)

Omar Besbes

Vikram S. Pandit Professor of Business and Reynolds Family Professor of Digital Economy in the Faculty of Business

Decision, Risk, and Operations Division

[Read More about Omar Besbes](https://business.columbia.edu/faculty/people/omar-besbes)

![Kanoria, Yash](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/person/photos/Jan2022-headshot-chosen.jpg.webp?itok=jEgI7lD_)

Yash Kanoria

John A. Howard Professor of Business

Decision, Risk, and Operations Division

[Read More about Yash Kanoria](https://business.columbia.edu/faculty/people/yash-kanoria)

## You Might Like

[Technology](https://business.columbia.edu/insights/topics/technology)

DateAugust 05, 2025

[![Astronaut in space, at the ISS, repairs and makes experiments. ](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/articles/images_upload/shutterstock_1478957909.jpg.webp?itok=wg7S_E79)](https://business.columbia.edu/insights/iss-space-research-vs-earth-impact)

Technology

### [Are Experiments in Space More Valuable Than Those on Earth?](https://business.columbia.edu/insights/iss-space-research-vs-earth-impact)

CBS research finds that NASA-sponsored experiments aboard the International Space Station lead to significantly more cited papers and patents, especially when public institutions are involved.

- [Read more about Are Experiments in Space More Valuable Than Those on Earth? about Are Experiments in Space More Valuable Than Those on Earth?](https://business.columbia.edu/insights/iss-space-research-vs-earth-impact "Are Experiments in Space More Valuable Than Those on Earth?")

[Business and Society](https://business.columbia.edu/insights/topics/business-society), [AI and Transformative Tech](https://business.columbia.edu/insights/ai-and-transformative-tech), [Technology](https://business.columbia.edu/insights/topics/technology)

DateAugust 19, 2025

[![A person gaming](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/articles/images_upload/shutterstock_2450818573.jpg.webp?itok=ffurhZHw)](https://business.columbia.edu/research-brief/digital-future/easier-games-more-revenue)

Business and Society, AI and Transformative Tech, Technology

### [Why Making Games Easier Can Boost Player Spending and Engagement](https://business.columbia.edu/research-brief/digital-future/easier-games-more-revenue)

Why is Candy Crush level 65 so difficult? According to new research from Columbia Business School, companies are often myopic in making online games challenging for players.

- [Read more about Why Making Games Easier Can Boost Player Spending and Engagement about Why Making Games Easier Can Boost Player Spending and Engagement](https://business.columbia.edu/research-brief/digital-future/easier-games-more-revenue "Why Making Games Easier Can Boost Player Spending and Engagement")

[Capital Markets and Investments](https://business.columbia.edu/insights/topics/capital-markets-investments), [Finance](https://business.columbia.edu/insights/topics/finance), [Financial Policy](https://business.columbia.edu/insights/topics/financial-policy)

DateAugust 13, 2025

[![Snapchat's Snap Inc. makes its IPO debut on the New York Stock Exchange in March 2017.](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/articles/images_upload/shutterstock_591327146.jpg.webp?itok=m9zAEboj)](https://business.columbia.edu/research-brief/regulations-costs-public-companies-ipo-decline)

Capital Markets and Investments, Finance, Financial Policy

### [Fewer Companies Are Going Public. Are Regulations Driving the Drop?](https://business.columbia.edu/research-brief/regulations-costs-public-companies-ipo-decline)

Public company numbers have fallen by half since the 1990s, but research by Professors Kairong Xiao and Michael Ewens finds regulatory costs account for only a small share of the decline, challenging a popular narrative about going and staying public.

- [Read more about Fewer Companies Are Going Public. Are Regulations Driving the Drop? about Fewer Companies Are Going Public. Are Regulations Driving the Drop?](https://business.columbia.edu/research-brief/regulations-costs-public-companies-ipo-decline "Fewer Companies Are Going Public. Are Regulations Driving the Drop?")

[Artificial Intelligence](https://business.columbia.edu/insights/topics/ai), [Business and Society](https://business.columbia.edu/insights/topics/business-society), [AI and Transformative Tech](https://business.columbia.edu/insights/ai-and-transformative-tech), [Technology](https://business.columbia.edu/insights/topics/technology)

DateJune 29, 2025

[![AI art](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/articles/images_upload/shutterstock_2417723547.jpg.webp?itok=QVldGPmn)](https://business.columbia.edu/research-brief/digital-future/human-ai-art)

Artificial Intelligence, Business and Society, AI and Transformative Tech, Technology

### [Beyond the Machine: Why Human-Made Art Matters More in the Age of AI](https://business.columbia.edu/research-brief/digital-future/human-ai-art)

New Columbia Business School research challenges assumptions about AI art's impact: Rather than diminishing human creativity, the presence of AI-generated art can actually enhance the perceived value of human-made work.

- [Read more about Beyond the Machine: Why Human-Made Art Matters More in the Age of AI about Beyond the Machine: Why Human-Made Art Matters More in the Age of AI](https://business.columbia.edu/research-brief/digital-future/human-ai-art "Beyond the Machine: Why Human-Made Art Matters More in the Age of AI")

[Distinguished Speaker Series](https://business.columbia.edu/taxonomy/term/14644), [Leadership](https://business.columbia.edu/insights/topics/leadership)

DateJune 17, 2025

[![André Villas-Boas, President of FC Porto, and Michele Montesi ‘23, Chief Strategy Officer of FC Porto, in a conversation moderated by CBS Professor Jonathan Knee](https://business.columbia.edu/sites/default/files-efs/styles/default_3_2_mobile_543x362/public/articles/images_upload/Andre%20Villas-Boas%20%26%20Michele%20Montesi%20-58.jpg.webp?itok=Gk6gqcku)](https://business.columbia.edu/insights/fc-porto-leadership-playbook)

Distinguished Speaker Series, Leadership

### [Leadership, Legacy, and the Business of Football: Inside FC Porto’s Reinvention](https://business.columbia.edu/insights/fc-porto-leadership-playbook)

FC Porto President André Villas-Boas and Chief Strategy Officer Michele Montesi ‘23 offered a candid look at leading one of Europe’s most storied clubs.

- [Read more about Leadership, Legacy, and the Business of Football: Inside FC Porto’s Reinvention about Leadership, Legacy, and the Business of Football: Inside FC Porto’s Reinvention](https://business.columbia.edu/insights/fc-porto-leadership-playbook "Leadership, Legacy, and the Business of Football: Inside FC Porto’s Reinvention")

## External CSS

## Homepage Breadcrumb Block

Copy link

✓

Thanks for sharing!

Find any service

[AddToAny](https://www.addtoany.com/ "Share Buttons")

[More…](https://business.columbia.edu/insights/digital-future-initiative/ai-shopping-agents#addtoany "Show all")

A2A
