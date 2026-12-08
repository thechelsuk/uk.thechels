---
layout: pages
title: About thechelsuk
seo_title: "About thechelsuk - Engineering Leader and Weak Notes Author"
seo_description: "About thechelsuk: engineering leader focused on people development, agile teams and flow, now writing Weak Notes, a working-in-public second brain."
permalink: /about
last_modified_at: "2026-10-04"
---

\* _This website is named "weak notes" as a play on words of the popular [Government](https://gds.blog.gov.uk/tag/week-notes-2/) Digital Service era [week](https://promo.cymru/resource-articles/weeknotes/) [notes](https://weeknot.es) [blogging](https://neilojwilliams.net/about/week-notes/) [style](https://jordanh.net/gds.html) about [working in the open by default](https://digitalbydefault.com/2025/07/14/make-things-open-reading-list/)- due to the likelihood, posting will be inconsistent, irregular, and having worked adjacent to, but not in, Government for 14 years._

![Banner photo - Running in Fulham, London, UK. November 2018. A 10km race by Adidas City Runs campaign where all entrants we sent a T shirt to keep and wear with their badge number on. Chip time was 47.22](/images/gh-header-image-cropped.webp)

A netizen and experienced engineering leader with a passion for people development, building teams, implementing agile methodologies, and focusing on flow and delivery. A broad history of working with teams using various programming languages, in fast-paced and regulated environments.

Has a track record of increasing team morale and motivation through a holistic people development style, recruitment, and introducing new ways of working. Has also developed strategies, technical roadmaps, architectural reviews, personal development frameworks, addressing technical debt and reducing cycle times significantly.

Holds an HND in Business Information Systems and an HNC in Business IT in Computing from Solent University. Was one of two people in his year to study French and Spanish at GCSE. Consumes an unhealthy amount of football, having seen {{site.data.teams | size }} teams play live, as well as podcasts, with {{ site.data.podcasts | size }} active subscriptions.

[Have a podcast recommendation?](https://github.com/thechelsuk/uk.thechels/issues/new?assignees=thechelsuk=podcast&template=podcast.md)

Currently on long term sick leave, read more about [disabilities and how they affect me here](/disability).

## Colophon

Hosted on [GitHub Pages](https://pages.github.com), the site uses [Jekyll](https://jekyllrb.com), a static site generator, on [Ruby](https://www.ruby-lang.org/en/) using the [liquid templating language](https://shopify.github.io/liquid/). It also uses GitHub Actions and [Python](https://www.python.org) for automation and additional compute at build time. Content is written in GitHub flavoured [Markdown](https://daringfireball.net/projects/markdown/). Data is stored in [Yaml](https://yaml.org) files. DNS and SSL by [Cloudflare](https://www.cloudflare.com). [VSCode for Mac](https://code.visualstudio.com/) as the IDE, supported by various plugins. [Working Copy](https://workingcopy.app/) on iOS as the Git client of choice. [Drafts](https://getdrafts.com/) App as the starting point for content creation.

The site is a [progressive web app](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) (PWA) and can be installed on devices from modern browsers. There is no cookies or tracking other than some of the CloudFlare protection and RUA. The site builds as static html and css, uses browser and Cloudflare caching and scores highly in performance scanning tools and in Lighthouse scores with 100% across the board. At the time of checking the site has [valid HTML](https://validator.w3.org/nu/?doc=https%3A%2F%2Fthechels.uk%2F) and [valid CSS](https://jigsaw.w3.org/css-validator/validator?uri=https%3A%2F%2Fthechels.uk&profile=css3svg). There is minimal JavaScript used on the site purely for the [Service Worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) for caching and offline support. The site also utilises a web App Manifest for Progressive Web App (PWA) support.

The font-family is a custom font, `thechelsuk`, hosted on the site and used throughout; code and breadcrumbs use `JetBrains Mono`, also hosted locally. If the custom font fails, the site falls back to the operating system's rounded or system font via `ui-rounded` and `system-ui`, and as a last resort `sans-serif`. This means it should look natural and native to the operating system in use should the primary font not work.

There are four themes, sunrise (red), day (blue), sunset (plum) and night (midnight), picked with the buttons in the header. The fifth button, system, follows your device: day in light mode, night in dark mode, which is also what a first visit gets. The site sets a variable in local browser storage to remember a picked theme\*, and clicking the asterisk after the title cycles through the four.

Every theme uses its colours for the same jobs: the background; text and headings; links; secondary text, such as footnotes, list numbers and post-type icons; the header band; table borders; and a tint for alternate table rows and code blocks. Post metadata is the text colour softened into the background. `Gold` is the accent on every theme: the header stripe and asterisks, rules and separators, callout bars, table header backgrounds and little bits of whimsy.

- Day: a `White Smoke` background, `Night` text, `Lapis Lazuli` for links, secondary text and the header band, `Gray Cloud` table borders and `Snow` alternate rows.
- Sunrise: a `Linen` background, `Bistre` text, `Burnt Umber` for links, secondary text and the header band, `Desert Sand` table borders and `Floral White` alternate rows.
- Sunset: a `Dark Purple` background, `Lavender Blush` text, `Lavender Pink` for links and secondary text, a `Byzantium` header band, `English Violet` table borders and `Aubergine` alternate rows.
- Night: a `Gunmetal` background, `Platinum` text, `Jordy Blue` for links and secondary text, an `Oxford Blue` header band, `Charcoal` table borders and `Space Cadet` alternate rows.

![Colour swatches for the four themes. Day: White Smoke f5f4f4, Night 04100d, Lapis Lazuli 005ca3, Gray Cloud b6b6b4, Snow fffafa. Sunrise: Linen f7efe1, Bistre 2e1f14, Burnt Umber 8b2f2f, Desert Sand dccab1, Floral White f9f3e8. Sunset: Dark Purple 2e2230, Lavender Blush f6eaf0, Lavender Pink f0b3d6, Byzantium 6e2f63, English Violet 4a3850, Aubergine 362839. Night: Gunmetal 222838, Platinum e3e7ef, Jordy Blue 8fbaff, Oxford Blue 151b2e, Charcoal 3a4258, Space Cadet 283044. Gold e0b84a on all four.](/images/colour-scheme.webp)

The site uses some icons to denote the type of content these should be self explanatory but ultimately these are all just decorative and non-functional. Certain content is presented in blocks that have a left border and an icon. `[]` denotes code, `>` for quotes, and `ⓘ` for callouts.

## Memberships

Proud to be featured and part of [personalsit.es](https://personalsit.es), [indieweb news](https://news.indieweb.org/en), [bubble.town](https://bubbles.town/source/thechels.uk), [sourcefeed.app](https://www.sourcefeed.app/feeds/ae38cdf5-79c1-4abc-a22d-f0a987288ee1), and [nuchronic.uk](https://nuchronic.uk).

Support the small indie web.

## In The Press

During an era of running a successful and pioneering football analytics website I had work published on the Chelsea FC website, [FourFourTwo](https://thechels.uk/fourfourtwo-cult-heroes) [magazine](https://thechels.uk/fourfourtwo-chelsea-vs-swansea), [Man City's match day programme](https://thechels.uk/man-city-programme), the [Daily Mail](https://www.dailymail.co.uk/sport/football/article-2282976/Frank-Lampard-scores-200th-Chelsea-goal.html), the [Independent](https://www.independent.co.uk/sport/football/european/valencia-penalty-gary-neville-chelsea-under19s-uefa-youth-league-a6892926.html) and various club fan sites including [Crystal Palace](https://theeaglesbeak.com/2014/08/08/view-from-the-opposition-part-1/), [Walsall](https://vitalfootball.co.uk/chelsea-a-fans-view/), Swansea, and Man City.

The associated [Twitter](/images/ChelseaStats.png) [account](https://web.archive.org/web/20160330035832/https://twitter.com/ChelseaStats), active from 2010 to 2018, peaked at 185,000 followers with a monthly reach of 8 million users worldwide all through organic growth and received acclaim from Opta Sports, Chelsea FC, BBC and other organisations. The account was ranked 4th most influential Chelsea twitter account by HITC in 2013. The account was closed due to Twiiter's ownership change, whilst it is also worth noting football statistics had become more mainstream and access to data had become less readily available given it's commerical importance to data businesses and it's adoption by clubs targeting performance gains such that the effort and maintenance outweighed the enjoyment. A new .uk domain was created and the previous .co.uk allowed to expire as content pivoted to a personal indie weblog.

## Terms

_This site contains affiliate links. I may earn a small commission at no extra cost to you for qualifying purchases._
