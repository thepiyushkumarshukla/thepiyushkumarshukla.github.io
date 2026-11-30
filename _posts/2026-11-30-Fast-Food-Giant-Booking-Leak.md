---
layout: post
title: "Fast Food Giant's Booking Leak"
date: 2026-11-30 08:00 +0530
categories: [Real-Life-Findings]
tags: [Real-Life-Findings]
image: /assets/fastfood-burger-fries.jpg
---

# Fast Food Giant's Booking Leak

What's up everyone. So this one is about kids' birthday parties. Yes, really.

The biggest fast food brand in the world lets parents book birthday parties for their kids at its restaurants. And the endpoint that serves those bookings? It served them to anyone. No login. No session. No token. Just open the URL and take the whole list.

My teammate and I found it together, reported it with a full video PoC — and then watched the brand silently patch it before the triager could even reproduce it, and get told our report was "Not Applicable."

Let me walk you through it.

### The Hunt Begins

I was testing the brand's website, authorized, with Burp on, doing what I always do — fuzzing. The target was `wp-admin/admin-ajax.php`, the WordPress AJAX endpoint, with a standard wordlist in Burp Intruder, watching for interesting `action` parameters.

And then one popped out:

`action=get_bookings`

Hmm. Bookings? On a fast food site? That sounded like customer data. So I sent the request. Without logging in. Without any session at all.

```http
GET /wp-admin/admin-ajax.php?action=get_bookings HTTP/2
Host: [REDACTED]
User-Agent: Mozilla/5.0
```

And the server said:

```http
HTTP/2 200 OK
Content-Type: application/json

{"bookings":[{"id":"1024","parent_name":"[redacted]","parent_email":"[redacted]","parent_mobile":"[redacted]","birthday_child":"[redacted]","rsvp_contact":"[redacted]","restaurant_id":"1042","restaurant_name":"[redacted]","slot":"12:00-14:00","date":"2026-08-02","created":"2026-07-28 10:14:22","status":"confirmed"}]}
```

**BOOM.** 200 OK. A full booking record, in clean JSON, with zero authentication.

No login required. No token or permission check anywhere. No authorization. The response was directly machine-readable JSON — the kind of thing you can scrape in a loop.

![birthday party](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/birthday-party.jpg)

### What Was Sitting Inside

This was not one record. The endpoint returned booking after booking, and every single one had the same fields:

- `parent_name` — the parent's full name
- `parent_email` — their email address
- `parent_mobile` — their phone number
- `birthday_child` — the child's name
- `rsvp_contact` — the RSVP contact details
- `restaurant_id` and `restaurant_name` — which restaurant, and where
- `slot` and `date` — when the party is happening
- `created` and `status` — when it was booked, and whether it was confirmed

Read that list again. These are children's birthday parties. A child's name, plus the parent's name, email and phone number, plus exactly which restaurant they will be at, on which date, at which time slot.

And the best part? You did not even need Burp. Or just visit the URL in your browser — paste it in, hit enter, and the JSON loads. That is the whole exploit. A URL.

![terminal](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/terminal-laptop.jpg)

### The Impact (Why This Is a P1)

An unauthenticated attacker could pull booking information belonging to any customer, without any login, session validation, CSRF token, or authorization check. And because the response is clean JSON, it can be scraped automatically, at scale.

- Leakage of personally identifiable information — parents and children
- Exposure of customer booking activity
- Privacy violations, plain and simple
- Targeted phishing and social engineering — you know the parent's name, their kid's name, the restaurant, the date and the time
- Harassment or abuse of customers
- Reputational damage for the brand, and possible regulatory and privacy compliance issues

If the endpoint returns all bookings globally, the impact is high to critical. And it did.

### Wait, It Gets Worse — They Patched It Silently

Here is where this story gets weird. And honestly, a little funny.

We submitted the report on 3 August, fully reproducible, with screenshots and a phone-recorded video PoC showing the exact request and the exact PII coming back.

Then the triager tried to reproduce it — and got a 400 Bad Request.

Why? Because the brand had already silently patched the vulnerability after reading our report, before the triager ever looked at it. At our side, the same request was now also returning a bad request. The bug was real, and someone had already fixed it.

But here is the twist: the submission got marked as **Not Applicable**.

Not applicable. A live endpoint, serving kids' birthday party PII to the whole internet, with a video PoC, marked not applicable — because the customer fixed it before triage could reproduce it.

My teammate and I pushed back, politely but firmly. We asked them to evaluate the report on the evidence captured *before* the patch — the video, the screenshots, the JSON — not on a dead endpoint that no longer existed because the customer had already fixed it. My teammate even asked, very reasonably: if this is not a vulnerability and no PII was exposed, would you mind if we shared the details publicly? That got their attention.

And in the end, the customer themselves confirmed it: the reported issue had been remediated. The state was changed to **Resolved**. The bug was real all along. It just got fixed faster than the triage process could move.

![burger](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/fastfood-burger-board.jpg)

## The Takeaway

- **Never** leave an AJAX action unauthenticated when it returns customer data. `admin-ajax.php` is one of the most fuzzed endpoints on WordPress — if an action returns PII, it needs server-side authentication.
- **Never** trust "nobody will find this action." I found it with a standard wordlist and Burp Intruder. Anyone can.
- **Never** return more than the requester is allowed to see. An endpoint should return only the bookings belonging to the authenticated user — or to authorized staff — and reject everyone else with a 401 or 403.
- **Always** review your other AJAX actions too. If one action is open, the next one probably is as well.
- And if you are a vendor triaging reports — judge the evidence as it was captured, not the endpoint as it looks after a silent patch. A bug that got fixed is still a bug.

Stay curious, but stay ethical. And if you ever see an `admin-ajax.php` action returning customer data with no login, you know what to do 😉
