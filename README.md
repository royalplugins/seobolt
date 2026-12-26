<div align="center">

# SEObolt

**A WordPress SEO plugin that shows what to fix on each page, adds the schema search engines read, and scores your content for AI search.**

[Website](https://royalplugins.com/seobolt/) · [Features](https://royalplugins.com/seobolt/features/) · [Pricing](https://royalplugins.com/seobolt/pricing/) · [Docs](https://royalplugins.com/support/seobolt/)

</div>

---

You publish good pages, but they don't rank, ChatGPT and Perplexity cite someone else, and you can't tell which fix would help. SEObolt checks each page as you work on it, lists what to change, and shows which pages bring visits, leads and sales, all inside WordPress.

## Contents

- [At a glance](#at-a-glance)
- [Find out why a page isn't ranking](#find-out-why-a-page-isnt-ranking)
- [Get cited by ChatGPT, Perplexity and Google's AI answers](#get-cited-by-chatgpt-perplexity-and-googles-ai-answers)
- [Decide which AI bots can read your site](#decide-which-ai-bots-can-read-your-site)
- [Add schema without writing code](#add-schema-without-writing-code)
- [Write titles and descriptions faster](#write-titles-and-descriptions-faster)
- [Help search engines find every page](#help-search-engines-find-every-page)
- [Stop losing visitors to dead links](#stop-losing-visitors-to-dead-links)
- [Show up in local searches](#show-up-in-local-searches)
- [Get WooCommerce products ready for search](#get-woocommerce-products-ready-for-search)
- [See which pages bring leads and sales](#see-which-pages-bring-leads-and-sales)
- [Switch from another SEO plugin](#switch-from-another-seo-plugin)
- [Manage client sites and teams](#manage-client-sites-and-teams)
- [What each plan includes](#what-each-plan-includes)
- [Works with](#works-with)
- [For developers](#for-developers)
- [Use it with an AI agent](#use-it-with-an-ai-agent)
- [Getting started](#getting-started)
- [Privacy and data](#privacy-and-data)
- [Questions](#questions)
- [Get SEObolt](#get-seobolt)

## At a glance

| Area | What you get |
|---|---|
| On-page SEO | 26 weighted checks, search previews, bulk editing and change history |
| AI search | A GEO score, crawler controls, llms.txt and Markdown pages |
| Schema | 67 templates, a visual builder, imports and validation |
| AI writing | Titles, descriptions, keywords and content from four AI providers |
| Technical SEO | Sitemaps, IndexNow, robots.txt, redirects, breadcrumbs and a 404 log |
| Local and store SEO | Locations, a store locator, and product and category markup |
| Results | Search Console, Google Analytics and WooCommerce figures, plus email reports |

## Find out why a page isn't ranking

Set a focus keyword, plus any secondary keywords, and SEObolt scores the page from 0 to 100, with a result and an explanation for every check. Published posts and pages are scored again in the background when you save.

<details>
<summary><strong>All 26 SEO checks</strong></summary>

| Group | Checks |
|---|---|
| Keyword use | Focus keyword is set; keyword in the title, near the start of the title, in the meta description, in the URL, in the first paragraph, in the content, in headings and in subheadings; keyword density |
| Titles and URLs | SEO title length, meta description length, URL length |
| Content | Content length, heading structure, subheading distribution, featured image, image ALT text |
| Links | Internal links, external links, outbound links that search engines can follow |
| Readability | Paragraph length, sentence length, sentence variety, passive voice, transition words |

</details>

You can change the targets to suit your site. The defaults are 600 words, 0.5% to 2.5% keyword density, a 120 to 160 character description and a title of up to 60 characters.

**In the editor**

- **Search preview:** see the desktop and mobile result while you write.
- **Page controls:** set the canonical URL, noindex and nofollow for each page.
- **Social previews:** set a separate title, description and image for Facebook and X.
- **Change history:** SEObolt keeps the last 10 versions of a post's SEO fields, and you can restore any of them.

**Across the whole site**

- **Templates:** build titles and descriptions from patterns with variables such as the title, site name and excerpt.
- **Quick and bulk edit:** change titles, descriptions, keywords, indexing and schema type from the post list. One bulk edit covers up to 500 posts.
- **Bulk analysis:** score all your existing content and sort out the weak pages.
- **SEO bar:** see a page's scores, links and indexing status as you browse your site, and run a PageSpeed check.

## Get cited by ChatGPT, Perplexity and Google's AI answers

AI tools need clear, well-sourced pages to quote. The GEO score (shown in the plugin as the AI Visibility Score) rates how ready a page is, from 0 to 100, and shows what is missing.

| Area | What it looks at |
|---|---|
| Content structure | Answers near the top, question headings, lists and tables, definitions, section length |
| Evidence | Statistics, quotes, cited sources, named entities, examples and recent data |
| Technical access | AI crawler access, content present in the page HTML, HTTPS |
| Authority | A named author, author schema, signs of first-hand experience, organization details |
| Freshness | Published and updated dates, outdated references, how often you update |
| Writing quality | Clear statements, promotional language, readability, paragraph length, keyword stuffing |
| Brand signals | Brand mentions, Wikipedia links and YouTube embeds |

Connecting [SEObolt Cloud](https://seobolt.io), our separate hosted dashboard, adds outside data to the last area: brand searches, Wikipedia presence and YouTube mentions.

**Files and signals for AI agents**

- **llms.txt:** a guide to your pages, posts and products for AI tools. It updates with your content, or you can write your own.
- **Markdown pages:** a plain-text version of each post for AI tools. This is off until you turn it on.
- **404 recovery block:** points an AI agent that lands on a missing page to your home page, sitemap and chosen pages.
- **Agent readiness:** a checklist of these settings, with one button to turn on the recommended ones.
- **Google Preferred Sources button:** lets readers pick your site as a preferred source on Google. Add it automatically, or with a block or shortcode.

## Decide which AI bots can read your site

You may want ChatGPT to cite you without your content being used for training. Pick one of four settings under **Tools > Robots.txt**:

| Setting | What it asks AI crawlers to do |
|---|---|
| Get cited, don't train | AI search and assistant crawlers may read your pages. Training crawlers stay out. |
| Block all AI | All named AI crawlers stay out. Normal search engines aren't affected. |
| Allow all AI | All named AI crawlers may read your site, including for training. |
| Custom | You write the rules yourself. |

Robots.txt rules are requests, and well-behaved crawlers follow them. SEObolt can also publish Content Signals, which state whether your content may be used for training, search or live AI answers.

- **Reach test:** check whether a firewall or CDN turns AI crawlers away.
- **Live view:** see the robots.txt file that visitors get.
- **AI crawler log:** see which bots read which pages, when they last came, the response they got and which pages they have never read. It keeps 90 days by default, and you can choose 7 to 365.

## Add schema without writing code

Schema tells search engines what a page is about and can make it eligible for rich results. SEObolt picks a type for each page automatically, or you choose one.

<details>
<summary><strong>All 67 schema templates</strong></summary>

| Category | Templates |
|---|---|
| Articles and pages | Article, Blog Post, News Article, Tech Article, Scholarly Article, Report, Web Page, About Page, Contact Page, Collection Page |
| Questions and learning | FAQ Page, How-To Guide, Course, Dataset |
| Products and offers | Product, Product with Reviews, Product with Rating, Individual Product, Offer, Review, Vehicle, Software / App |
| Services and finance | Service, Professional Service, Financial Service, Financial Product, Bank Account, Legal Service |
| Organizations and people | Organization, Corporation, Educational Organization, Sports Organization, Person, Music Group |
| Local and medical | Local Business, Restaurant, Auto Dealer, Travel Agency, Medical Business, Medical Clinic, Physician, Hospital, Dentist |
| Places, stays and property | Place, Hotel, Lodging Business, Tourist Attraction, Civic Structure, Real Estate Agent, Real Estate Listing, Apartment Complex |
| Events and jobs | Event, Business Event, Music Event, Sports Event, Theater Event, Festival, Job Posting |
| Media and recipes | Recipe, Video, Movie, Book, Music Recording, Podcast, Podcast Episode, TV Series, Image Gallery |

</details>

- **Visual builder:** add, nest and reorder properties, fill them from post details such as title, date and author, and save reusable templates.
- **Display conditions:** apply a schema to a post type, a category or specific posts.
- **Imports:** bring in schema from a URL, pasted HTML or JSON-LD, or write your own JSON.
- **Validation:** a schema score checks required and recommended properties, images, dates, authors and rich result eligibility.
- **FAQ and How-To blocks:** add questions or steps in the block editor with matching schema. Elementor's nested accordion can produce FAQ schema too.
- **Author and archive schema:** add job titles, expertise and social profiles to authors, and choose a type for category and tag pages.
- **Languages:** add the page language and its translations on sites that use WPML or Polylang.

## Write titles and descriptions faster

The AI assistant sits in the editor and works from the post you're on.

- **What it does:** generates titles and meta descriptions, suggests keywords, optimizes or expands content, and answers your own prompts.
- **Your style:** set a default country, tone, audience and language.
- **Your choice of AI:** use OpenAI, Claude, DeepSeek or Gemini with your own key, and pick the model.
- **Cost control:** choose which user roles and post types can use AI, and see the month's requests. Each person is limited to 10 requests a minute, 60 an hour and 300 a day.

## Help search engines find every page

- **XML sitemaps:** posts, pages, custom post types, categories, tags and authors, with 1,000 entries per file by default. You choose what goes in.
- **Image, video and news sitemaps:** find images in your content, videos from YouTube, Vimeo or your own site, and news from the last 48 hours.
- **IndexNow:** tells Bing, Yandex and other IndexNow engines when you publish or update. It's on by default for plans that include it, and it stays off on sites that discourage search engines.
- **Google Indexing API:** submit pages by hand, in bulk or on publish. Google supports this for job posting and livestream pages.
- **Breadcrumbs:** a trail with matching schema and your own separator, labels and home link.
- **Site verification:** add codes for Google Search Console, Bing and Pinterest.
- **Cleaner URLs:** remove `/category/` from addresses and redirect attachment pages.

## Stop losing visitors to dead links

- **404 log:** see each missing address, its hits and the page that linked to it. The log keeps up to 1,000 addresses by default and exports to CSV.
- **Redirects:** turn a 404 into a redirect from the log, or add your own. Types are 301, 302, 307, 308, 410 and 451, with exact, prefix or regex matching.
- **Redirect lists:** import and export CSV files, count hits and pause a rule without deleting it.
- **Broken link checker:** checks external links in the background each day. You can recheck, redirect or dismiss each result.
- **Internal link suggestions:** offers up to eight related posts to link to, and favors posts nothing links to yet.
- **External link rules:** add nofollow or open links in a new tab, with lists of domains to include or skip.

**Images** get attention too. SEObolt can fill in missing ALT text and titles from the file name.

## Show up in local searches

- **Business details:** name, address, coordinates, phone numbers, price range, opening hours and social profiles, published as local business schema.
- **Business types:** choose from more than 100, from animal shelters to auto repair.
- **Multiple locations:** give each branch its own page, address and hours.
- **Store locator:** list every location with search, opening hours and directions, using a block or shortcode.
- **Locations map file:** a KML file that lists your locations.
- **Local SEO score:** nine checks show what is missing, such as coordinates, hours, a logo or a contact page.

## Get WooCommerce products ready for search

- **Product schema:** price, availability, brand and review ratings, without a second copy from WooCommerce.
- **Product identifiers:** GTIN, EAN, UPC, ISBN and MPN fields.
- **Titles and descriptions:** patterns for products and categories, plus bulk generation for products that have none.
- **Out-of-stock products:** kept out of search and the sitemap by default. You can turn this off.
- **Cart, checkout and account pages:** set to noindex.
- **Category addresses:** remove `/product-category/`, with redirects from the old addresses.
- **Sale prices:** show the regular price and the sale end date in schema.
- **AI product copy:** long and short descriptions, plus ALT text for up to 20 gallery images at a time.
- **Product FAQs:** add questions to a product with matching schema.
- **Subscriptions, memberships and currencies:** schema for WooCommerce Subscriptions and Memberships, and prices in the shopper's selected currency.

## See which pages bring leads and sales

Connect Google with one sign-in and no API setup. The Analytics screen has seven tabs:

| Tab | What it answers |
|---|---|
| Dashboard | How are my scores, organic visits, leads, revenue and AI visits doing? |
| Conversions | Which pages, channels and sources bring key events and revenue? Which rank well but convert nobody? |
| Search | Which pages and keywords get clicks, and what moved? |
| Site Analytics | Which content has weak scores, few links or falling traffic? |
| Rank Tracker | How do my chosen keywords move day by day in Search Console? |
| AI Traffic | How many visits, leads and orders come from ChatGPT, Perplexity, Gemini, Copilot, Claude and others? |
| AI Crawlers | Which AI bots visit, and what do they read? |

**Email reports** go out weekly or monthly to as many as 50 addresses. They cover clicks, impressions, click rate, position, and the pages and searches that moved most. You can add your own logo.

## Switch from another SEO plugin

- **Import:** preview and copy titles, descriptions, focus keywords, canonical URLs and noindex settings from Yoast SEO, Rank Math, All in One SEO and SEOPress. Your existing SEObolt data is kept unless you choose to overwrite it.
- **Redirects:** bring them over from Yoast SEO Premium and Rank Math.
- **Rank Math schema:** preview, migrate and roll back.
- **Leftover data:** find what old SEO plugins left in your database and remove it, with a backup you can restore.
- **Settings file:** export settings, redirects, 404 logs and post SEO data to another site.

## Manage client sites and teams

- **Roles:** choose who sees the SEO box in the editor.
- **White label:** set your own plugin name, description, author, website and menu icon, and hide our links and the License page.

## What each plan includes

| Feature | Starter | Pro | Business | Agency |
|---|:---:|:---:|:---:|:---:|
| 26 SEO checks and GEO score | Yes | Yes | Yes | Yes |
| Page, image and taxonomy sitemaps | Yes | Yes | Yes | Yes |
| 404 log, exact and prefix redirects | Yes | Yes | Yes | Yes |
| robots.txt, AI crawler controls and llms.txt | Yes | Yes | Yes | Yes |
| Search Console data and AI crawler log | Yes | Yes | Yes | Yes |
| Basic WooCommerce SEO | Yes | Yes | Yes | Yes |
| FAQ and How-To block schema | Yes | Yes | Yes | Yes |
| Secondary keywords | No | Yes | Yes | Yes |
| Schema builder, 67 templates and imports | No | Yes | Yes | Yes |
| AI writing credits each month | None | 500 | 2,500 | 10,000 |
| Local SEO and store locator | No | Yes | Yes | Yes |
| Conversions and full AI Traffic report | No | Yes | Yes | Yes |
| Email reports | No | Yes | Yes | Yes |
| Regex and bulk redirects, broken link checker | No | Yes | Yes | Yes |
| News and video sitemaps, IndexNow | No | Yes | Yes | Yes |
| Block editor, Elementor, Divi and Beaver Builder panels | Yes | Yes | Yes | Yes |
| WPBakery, Oxygen, Bricks, Avada and Thrive Architect panels | No | Yes | Yes | Yes |
| Plugin imports, REST API and webhooks | No | Yes | Yes | Yes |
| Preferred Sources button | No | Yes | Yes | Yes |
| GTIN and MPN product identifiers | No | Yes | Yes | Yes |
| Rank tracker | No | No | Yes | Yes |
| Sale price schema, product FAQs, AI product copy | No | No | Yes | Yes |
| Subscription, membership and currency schema | No | No | No | Yes |
| White label | No | No | No | Yes |

## Works with

| Type | Supported |
|---|---|
| Editors and builders | Block editor, Elementor, Divi, Beaver Builder, WPBakery, Oxygen, Bricks, Avada, Thrive Architect |
| Store | WooCommerce, WooCommerce Subscriptions, WooCommerce Memberships |
| Currency switchers | WooCommerce Multilingual, CURCY, WOOCS, Aelia Currency Switcher |
| Languages | WPML, Polylang |

## For developers

**REST API:** routes under `seobolt/v1` cover posts and their SEO data, analysis, bulk updates, redirects, 404s, schema, sitemaps, local SEO, settings and image ALT text. Send your key in the `X-SEObolt-API-Key` header. Keys can be read-only.

**Webhooks:** signed JSON requests, tried up to three times, for updated post SEO, created or deleted redirects, new 404s, local SEO changes and image text changes.

| Use in a page or theme | What it shows |
|---|---|
| `[seobolt_store_locator]` | All locations, with search, hours and directions |
| `[seobolt_contact_info]` or `[seobolt_address]` | Your business contact details |
| `[seobolt_preferred_source]` | The Google Preferred Sources button |
| `seobolt_the_breadcrumbs()` | The breadcrumb trail, in a theme template |

**WordPress abilities:** on WordPress 6.9 and later, SEObolt registers its read and write actions with the Abilities API, with a permission check on each one.

## Use it with an AI agent

With [Royal MCP](https://github.com/royalplugins/royal-mcp), an AI agent such as Claude or ChatGPT can run the SEO analysis, read or refresh the GEO score, and update SEO titles and descriptions. It can also change a post's schema, list 404s and broken links, and read Search Console results.

Try requests like these:

- "Analyze my pricing page and rewrite the title and description to fix what failed."
- "Which pages lost the most positions in the last 28 days?"
- "List the 404s with the most hits and suggest where each should redirect."

[Royal MCP Pro](https://royalplugins.com/royal-mcp-pro/) adds bulk updates of SEObolt titles, descriptions and keywords, for up to 100 posts in one request.

## Getting started

1. Upload the plugin under **Plugins > Add New** and activate it.
2. Enter your key under **SEObolt > License**.
3. Follow the setup wizard to set your site type, logo and sitemap.
4. Connect Search Console and Google Analytics under **SEObolt > Settings > Connections**.
5. If you're switching, open **SEObolt > Tools > Import / Export** and preview the import.
6. Go to **SEObolt > Analytics > Site Analytics** and analyze all your content.

## Privacy and data

- **On your site:** scores, redirects, logs and SEO fields are stored in your own database.
- **Visitors:** the 404 log stores a shortened IP address. The AI crawler log stores no IP addresses or browser details.
- **Royal Plugins:** handles licensing, updates, AI requests that use credits, and the Google connection.
- **AI providers:** with your own key, requests go straight to the provider you chose.
- **Other services:** IndexNow, PageSpeed Insights, Google Analytics and SEObolt Cloud are contacted when you use those features. While the AI crawler log is on, SEObolt also downloads public crawler address lists from OpenAI and Perplexity each week.
- **Uninstall:** your SEO data stays unless you choose to delete it. Saved keys and Google connections are removed either way.

## Questions

**Will I get duplicate meta tags if my old SEO plugin is still active?**
No. SEObolt detects Yoast SEO, Rank Math, All in One SEO, SEOPress, The SEO Framework, Slim SEO and Squirrly SEO, and holds back its own tags while one is running.

**Do I need my own AI key?**
No. Your plan's monthly credits cover AI requests, and your own key uses none of them. AI writing needs the Pro plan or higher either way.

**Does the rank tracker check live Google results?**
No. It uses positions from your Search Console account, so a keyword shows data once Google has shown your site for it.

**Can AI Traffic count visits from Google's AI Overviews?**
No. Google reports those visits as normal search visits, so no separate figure is available.

**Will page caching affect the AI crawler log?**
Yes. A page served from a cache never reaches WordPress, so the log shows fewer visits than really happened.

**Can I turn off the parts I don't need?**
Yes. Features such as sitemaps, redirects, breadcrumbs and local SEO are modules you can switch on or off from the SEObolt dashboard.

## Get SEObolt

SEObolt is a paid plugin. Every plan includes a year of updates, email support and a 30-day money-back guarantee. **[See plans and pricing](https://royalplugins.com/seobolt/pricing/)**

For a free check of any page, try the [SEObolt Chrome extension](https://github.com/royalplugins/seobolt-chrome-extension), the [meta tag checker](https://royalplugins.com/tools/meta-tag-checker/) or the [schema validator](https://royalplugins.com/tools/schema-validator/).

**Requirements:** WordPress 5.8 or later, PHP 7.4 or later.

## About this repository

This is the product page for SEObolt. The plugin itself is delivered through [royalplugins.com](https://royalplugins.com), so its code isn't here. The repository also holds three free browser tools under the Apache License 2.0: a [meta tag analyzer](tools/meta-tag-analyzer), a [robots.txt tester](tools/robots-txt-tester) and a [Google result preview](tools/serp-preview). For help, see the [documentation](https://royalplugins.com/support/seobolt/).

---

More from Royal Plugins: [GuardPress](https://github.com/royalplugins/guardpress) · [SiteVault](https://github.com/royalplugins/sitevault) · [ForgeCache](https://github.com/royalplugins/forgecache) · [FormForge](https://github.com/royalplugins/formforge) · [Royal Affiliates](https://github.com/royalplugins/royal-affiliates) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
