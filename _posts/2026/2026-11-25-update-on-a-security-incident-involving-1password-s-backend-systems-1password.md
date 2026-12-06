---
date: 2026-11-25
title: "Security incident at 1Password handled well"
seo_description: "1Password says an attacker copied some customers' names and sign-in email addresses, but vault data was not affected. A short note on why that is by design."
cited: "1Password"
link: https://1password.com/blog/update-on-nov-2026-security-incident
tags:
layout: "post"
type: "linked"
syndicate: "[mastodon, bluesky]"
---

Exactly by design, 1Password does not have access to your data and it's secure and encrypted.

> An attacker gained access to some of our backend systems and copied a limited amount of customer account information from a subset of our customers, including the names and email addresses that customers use to sign into 1Password.
>
> Your vault data, the items in them, and the keys that protect them are safe and were not affected. 1Password does not have access to your password or secret keys.
>
> We implemented containment measures, restored clean versions of the affected service, and have triggered a rotation of internal credentials.
>
> You do not need to update anything in your 1Password account.
>
> We recommend being cautious of phishing attempts in the form of unexpected emails about 1Password, such as invitations or account recovery requests that you did not initiate.
>
> 1Password apps and services are working normally.
