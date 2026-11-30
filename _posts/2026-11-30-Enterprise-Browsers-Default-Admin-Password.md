---
layout: post
title: "Enterprise Browser's Default Admin Password"
date: 2026-11-30 08:00 +0530
categories: [Real-Life-Findings]
tags: [Real-Life-Findings]
image: /assets/browser-admin-hero.jpg
---

# Enterprise Browser's Default Admin Password

What's up everyone. This one paid the most I have ever earned from a single bug — and the whole thing was one word long.

The target is a company that builds an enterprise browser — the kind of browser companies install on employee machines to control what their people can reach on the internet. Their public website is published by a CMS, and the CMS has an admin panel. The admin panel lives at `/ea-admin`, out in the open, on the public internet.

Now here is the part that made me stop and re-read the page. That admin panel's login does not ask for a username. It asks for exactly one thing: a single shared "team password". One password, for everyone, for the whole admin panel.

And that password was the default.

### The Exact Request

This is the entire attack. Three headers and a JSON body:

```http
POST /ea-admin/api/login HTTP/1.1
Host: <host>
Content-Type: application/json

{"password":"[companyname]admin"}
```

That is it. No username, no second factor, no CAPTCHA. The password was `[companyname]admin` — the company name plus "admin", the default the CMS ships with, never changed.

The server answered:

```http
HTTP/1.1 200 OK

{"ok":true,"token":"<token>"}
```

One word, and the server handed me a full admin token with publish rights over the company's production website.

Think of it like a safe. The safe itself is solid steel, the lock is expensive, the door is thick. But the combination is printed in the instruction manual, and nobody ever changed it. You don't need to pick the lock — you just read the manual.

### Proving the Token Was Real

A token in a JSON response is a claim, not proof. So I proved it, step by step, using only read-only requests:

```http
GET /ea-admin/api/me HTTP/1.1
Authorization: Bearer <token>

{"ok":true,"siteShortName":"<redacted>"}
```

Live admin session, confirmed. Then:

```http
GET /ea-admin/api/dashboard-data HTTP/1.1
Authorization: Bearer <token>
```

That confirmed the production site and its publish state — this token was not a demo or a staging account. It was the real admin session for the real production website.

### What That Token Could Do

From that admin panel, an attacker could:

- View and edit customers, hosted pages, active and inactive customers, and uploaded files
- Delete files and logs, and perform full CRUD on the site's content
- Publish content or redirects to the production website — deface it, or redirect visitors anywhere
- Control what gets sent to people downloading the enterprise browser itself

That last one is the nightmare scenario. The browser is downloaded from this company's site. If you can publish to the production website, you can tamper with what thousands of employees download and install. That is not a website bug — that is a supply-chain bug wearing a website bug's clothes.

And one more thing: the login endpoint had **no rate limiting and no lockout**. No 429, no "too many attempts", nothing. An attacker could try passwords forever, as fast as they wanted. I also checked whether the panel enforced anything else — it did not.

### What I Did NOT Do

This matters, so let me be precise. I did not touch any customer data. No PII, no page content, no customer records were observed. The exposure was limited to metadata and branding assets — about 7,291 of them, images, pages, collections, and API resources. And the publish capability? I proved it with a response differential, not by publishing anything: a `GET /api/publish` returned 200 with the token and 401 without it. The POST that would actually publish something was never sent. Proving you *can* do something is not the same as doing it.

![Admin dashboard on a dark screen](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/admin-dashboard.jpg)

### The Timeline

- **10 Sep 2026** — I submitted the report with a full video PoC. I also told the team plainly: this is a private program, but anyone can try this — just open the admin login page, type the password, and you have full admin access. Two misconfigurations in one: an admin panel that was never meant to be public, and a default credential on it.
- **11 Sep 2026** — The next morning the password stopped working. I messaged the team: it looks like you resolved this without any confirmation — can you please confirm the bug was fixed? A silent fix is still a fix, but a hunter deserves to know.
- **18 Sep 2026** — The team confirmed: they had been rotating the password the day they received my submission, and were working on more hardening around the topic. I also flagged the missing rate limiting on the login endpoint and asked them to focus on that too.
- **24 Sep 2026** — The submission was marked Resolved and closed. Priority P1. Reward: **$4,000** and 40 points — my biggest single bounty.

### One More Thing I Found on the Same Program

A month later, on 07 Oct 2026, I sent the team a second finding from the same program, with a full step-by-step PoC script. Their live production download portal was serving a JavaScript bundle that was still configured for the staging environment: the bundle itself said `production:false`, pointed at a staging Auth0 domain, referenced staging API URLs that no longer resolved, and embedded a dead API Gateway reference — the same dead gateway reference also appeared in another production host's bundle.

And I want to be careful with my words here, exactly as I was in the report: I am **not** claiming that this immediately gives an attacker production access or customer data. What it proves is a real deployment and environment-separation failure — a live production application shipping a configuration that explicitly identifies itself as non-production and points at staging infrastructure. That is how a small misconfiguration becomes a much bigger incident later, if any trust or control is ever shared between those environments.

### The Fix

- **Rotate the shared secret immediately** — never use a product's default credential. (The team did this the same day.)
- **Replace the shared secret with per-user accounts** with SSO or MFA. One password shared by a whole team is not an access control — it is a rumour.
- **Add rate limiting and lockout on the login endpoint.** A login page with no attempt limit is an invitation to brute force.
- **Require MFA on the public admin panel**, and do not expose the admin panel to the public internet at all if it does not need to be there.

![A man working on a laptop late at night in a dark office](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/laptop-night.jpg)

## The Takeaway

- **A default credential is not a password — it is a public fact.** `[companyname]admin` was written in the product's own documentation. Anyone who read the manual owned the admin panel.
- **A login with no username field is a smell.** If the only thing between the internet and your admin panel is one shared word, that word is doing the job of a username, a password, and a second factor — and failing at all three.
- **Prove capability, don't exercise it.** A 200-with-token versus 401-without is full proof of a publish capability. You never need to actually publish anything to prove it.
- **No rate limiting turns a bad password into a free brute-force target.** Even a strong password falls eventually when the server lets you guess forever.

> "Trust, but verify."
> — Ronald Reagan

The admin panel trusted anyone who knew one default word. It never verified who they were — because there was nothing to verify against.
