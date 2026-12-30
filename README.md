<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Smit Joshi, software developer at Odoo, working on accounting. AI reads, rules check, people decide.">
</picture>

I work on accounting and invoicing at [Odoo](https://www.odoo.com), where I turn each country's tax and e-invoicing rules into features. In my own projects I build backend systems that use AI to read messy input, plain code to check it, and a person to decide when the answer isn't certain.

**[Portfolio](https://smit-portfolio-kappa.vercel.app)** · **[Blog](https://smit-portfolio-kappa.vercel.app/blogs)** · **[LinkedIn](https://www.linkedin.com/in/smit-joshi-ab1062224/)** · **[X](https://x.com/smitjoshi28)** · **[joshismit2812@gmail.com](mailto:joshismit2812@gmail.com)**

## Projects

**[FreightFlow AI](https://github.com/smitzo/Finance_Agent)** · [live demo](https://freightflow-ai-steel.vercel.app)<br>
Audits freight bills against the contract, shipment and proof of delivery. Clean bills are approved, wrong ones disputed, and uncertain ones wait for a manager, even across a restart.<br>
<sub>Python, FastAPI, LangGraph, Celery, PostgreSQL, React</sub>

**[Mediclaim OS](https://github.com/smitzo/Mediclaim-OS)** · [live demo](https://mediclaim-os.vercel.app)<br>
Turns medical claim PDFs into checked records and links each value to the page it came from. If the AI model is unavailable, text rules take over and the claim goes to review.<br>
<sub>Python, FastAPI, LangGraph, Celery, PostgreSQL</sub>

**[SwiftRoute](https://github.com/smitzo/SwiftRoute)** · [live demo](https://swiftroutedep.vercel.app)<br>
Catches deliveries that will fail before the van leaves, by reading customer replies in English or Hinglish and checking them against the route. Tested on 24 hand-labelled replies, with the misses published.<br>
<sub>Python, FastAPI, PostgreSQL, React, TypeScript</sub>

**[DataBoom](https://github.com/smitzo/DataBoom)** · in progress<br>
Generates realistic test data from a PostgreSQL schema, with every foreign key valid and every run repeatable from a seed.<br>
<sub>Python, FastAPI, PostgreSQL, Next.js</sub>

**[Memory pool allocator](https://github.com/smitzo/memory-pool-allocator)**<br>
A fixed-block allocator where allocating and freeing are both O(1), because the free list lives inside the free blocks.<br>
<sub>C++17, CMake</sub>

## Open source at Odoo

I contribute as [@smjo-odoo](https://github.com/smjo-odoo). Some of my merged work:

| Area | Change |
| :-- | :-- |
| Greece | [E-invoicing for government customers](https://github.com/odoo/odoo/pull/248130) over the Peppol network |
| India | [Stored request data](https://github.com/odoo/odoo/pull/241704) for every e-invoice and e-Way Bill |
| European Union | [A button to create tax mappings](https://github.com/odoo/odoo/pull/211161) for One Stop Shop VAT |
| Indonesia | [Clearer QRIS payment settings](https://github.com/odoo/odoo/pull/285592) |
| All countries | [Stopped tax groups being deleted while in use](https://github.com/odoo/odoo/pull/245243), with a [faster usage check](https://github.com/odoo/odoo/commit/96ffb1f98b) |

In review: [trusted timestamps for accounting documents](https://github.com/odoo/odoo/pull/306994) in Japan.

## Writing

- [The Life of an Odoo Pull Request](https://smit-portfolio-kappa.vercel.app/blogs/life-of-an-odoo-pull-request)
- [Why Odoo Never Merges a Pull Request Directly](https://smit-portfolio-kappa.vercel.app/blogs/why-odoo-never-merges-directly)

## Tools I use

**Backend:** Python, Odoo, FastAPI, Django, Node.js, PostgreSQL, Redis, Celery<br>
**Frontend:** TypeScript, JavaScript, React, Next.js, Owl, Tailwind CSS<br>
**Also:** C++, Docker, Git
