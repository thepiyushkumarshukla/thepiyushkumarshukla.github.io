---
layout: post
title: "Luggage Giant's Predictable Repair PDFs"
date: 2026-11-30 08:00 +0530
categories: [Real-Life-Findings]
tags: [Real-Life-Findings]
image: /assets/luggage-suitcase-hero.jpg
---

# Luggage Giant's Predictable Repair PDFs

![Premium suitcase in a dark airport terminal](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/luggage-suitcase-hero.jpg)

What's up everyone. So this one starts with a broken suitcase.

I was testing the repair flow of a global luggage brand — the world's largest travel luggage company. You submit a repair request online: your name, your email, your home address, and what's wrong with the bag. The site then gives you a PDF receipt of your repair form. Normal stuff. You click "print request PDF", a PDF downloads, you close the tab.

But this time I actually looked at the URL of that PDF. And I just stared at it for a second.

### The Filename Gave Everything Away

The PDF lived at a URL ending in something like this:

```
ro-20260708539701.pdf
```

Let me decode that for you, because once you see it, you can't unsee it:

- `ro` — repair order. Makes sense.
- `20260708` — the date the request was submitted. 8th July 2026. That's the date I submitted mine.
- `539701` — a number. And this is the interesting part.

That last number is not random. It's sequential. Like a token number at a bank, or a queue number at a clinic — 539699, 539700, 539701, 539702, one after another. My request was 539701. The person before me was 539700. The person after me, 539702.

Think of it like house numbers on a street. If you know one house is number 42, you don't need a map to find number 41 and 43 — you just walk next door. Same thing here. The filename is the address, and the addresses are in order.

![Luggage repair workshop bench](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/repair-workshop.jpg)

### The Request (And the Missing Check)

Here is the exact request that downloads my own repair PDF:

```http
GET /<container>/ro-20260708539701.pdf HTTP/1.1
Host: <storage>.blob.core.windows.net
```

That's it. No login cookie. No session token. No "are you the owner of this file?" check. The server's only question is: does a file with this name exist? If yes, here you go.

Imagine a locker room where every locker opens with the same key, and the only thing protecting your stuff is that nobody knows your locker number. Now imagine the locker numbers are written in order on the wall. That's this bug.

So I did the obvious test. I changed one digit — 539701 to 539702 — and requested the file:

```http
GET /<container>/ro-20260708539702.pdf HTTP/1.1
Host: <storage>.blob.core.windows.net
```

And the server handed me someone else's repair form. A real customer's PDF. Full name, email address, postal address, and their repair details. A person who had never met me, never shared anything with me — their private form, in my browser, because I added 1 to a number.

I tried a few nearby numbers too — before and after mine — and they worked the same way. Every number was another customer's form.

### Why This Is a P1, Not a Cute Trick

These PDFs are not receipts with an order number and a "thank you". They contain:

- full name
- email address
- postal (home) address
- repair and problem details — which also tells an attacker what expensive luggage this person owns, and where they live

With that, an attacker can do real damage. Targeted phishing — "your repair is ready, click here to pay". Social engineering — "hi, I'm calling from the repair team, can you confirm your address?" Or just quiet groundwork for identity theft. And the worst part: the victim would never know. There is no login to alert them, no suspicious activity on their account, because the attacker never touched their account. The files are just sitting there, publicly reachable, one number at a time.

And it's not one file. Any number in that sequence is a customer. An attacker could write a tiny script, loop from 539000 to 540000, and download a thousand people's forms while having coffee. That's the scale of it.

![Stack of documents on a dark desk](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/documents-stack.jpg)

### How I Found It

Honestly? By submitting my own repair request and actually looking at the URL I got back. Most people download the PDF and close the tab. I looked at the filename and thought — wait, that date is today, and that number looks like it just counts up.

So I tested it on my own file first (always test on your own stuff first), then changed the number by one. That was the whole discovery. No fancy tooling, no scanner, no brute force — just reading a filename and asking "what if I add 1?"

### The Timeline

- **08 Jul 2026** — I submitted the report with screenshots and the accessed customer PDFs attached as proof (attached to the report only, never shared anywhere public).
- **09 Jul 2026** — Bugcrowd validated it, confirmed it was reproducible, and marked it Triaged. A few hours later the status moved to Unresolved — which on Bugcrowd means the bug is accepted as a real, valid issue, and now it's on the company to fix it.
- **01 Aug 2026** — almost a month later, still Unresolved. I messaged them: please fix this before a bad actor finds it.
- **25 Aug 2026** — still Unresolved. I messaged again, more firmly this time. This is customer data sitting open on the internet.
- **Nov 2026 (today)** — as I'm writing this, the status is still Unresolved.

To be fair — "Unresolved" doesn't mean ignored, it means not fixed yet. But four months is a long time for a P1 that leaks customer PII with zero authentication. That's why I'm writing this up now.

### The Fix (Three Lines, Basically)

- **Use random filenames.** A UUID or a long random token instead of a sequential number. If the name can't be guessed, the file can't be found by guessing.
- **Check ownership before serving the file.** Even with a random name, the server should ask: is the logged-in user the owner of this document? If not, no download.
- **Or use short-lived signed URLs.** A link that works for 15 minutes for exactly one user, then dies. Even if someone sees it, it's useless five minutes later.

Any one of these kills the bug. All three together, and this class of bug is dead forever.

![Suitcases on an airport baggage carousel](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/airport-luggage.jpg)

## The Takeaway

- **Sequential IDs in public URLs are an open door.** If your file, order, or document name is just a counter, anyone can walk the whole sequence.
- **"Does this file exist?" is not an authorization check.** The server has to ask "does this file belong to the person asking?" — every single time.
- **A filename is part of your security design.** It looks boring, it's not boring. The moment a filename contains a date and a counter, it's a map.
- And the oldest lesson in this field: test your own features like an attacker would. I found this one by reading a filename and adding 1.

Stay curious, but stay ethical. And if you ever see a predictable filename on a file that holds someone's personal data, you know what to do 😉
