---
date: 2026-12-30
title: "Anthropic removes Claude app system scanner after privacy backlash"
cited: ""
link: https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
seo: "Anthropic has disabled a device-fingerprinting mechanism in Claude Desktop for Windows and macOS after a researcher uncovered an extensive data-collection module called Umber Finch."
tags:
layout: "post"
type: "linked"
syndicate: "[mastodon, bluesky]"
---

> Anthropic has disabled a device-fingerprinting mechanism in Claude Desktop for Windows and macOS after a researcher uncovered an extensive data-collection module called Umber Finch.
>
> The undocumented component scanned systems for more than 120 data points and was discovered after a Chinese software developer reverse-engineered Claude Desktop version 20.3155.1, the most recent Windows version at the time.
>
> Addy Osmani, a member of Anthropic's technical staff working on Claude Code, confirmed that the data collection module was present, but said it was enabled only for some accounts, as part of a test designed to identify Claude access resellers.
>
> Extensive data collection
> Wild Variable found that the scanning component (resources/umber-finch.bin) performed 153 native system queries and generated a report containing 136 data fields.
>
> The collected information extended well beyond conventional application telemetry, encompassing persistent machine identifiers, security software, and user session activity:
