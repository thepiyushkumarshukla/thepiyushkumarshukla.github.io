---
layout: post
title: "US Government IDOR: Group Takeover"
date: 2026-11-30 08:00 +0530
categories: [Real-Life-Findings]
tags: [Real-Life-Findings]
image: /assets/us-government-capitol.jpg
---

# US Government IDOR: Group Takeover

![US Government Great Seal](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/us-government-seal.png)

What's up everyone. So I was testing the groups feature on a US government data-sharing platform — the kind of place where people join groups to share data, get notifications, and work together. Nothing too crazy. I had two test accounts of my own, an attacker account and a victim account, and I was just clicking around the group join flow with Burp on.

Let me walk you through it.

### The Hunt Begins

Groups. That's it. That's the feature.

![group](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/idor-groups-team.jpg)

I joined a group with my attacker account, the normal way, like any normal user would. Group ID `2097`, my own user ID `23899`. And then I looked at the request Burp had captured.

And there it was. Sitting right there in the JSON body, in plain sight:

```json
{"groupId":2097,"userId":23899}
```

Wait… what? 😂

The server was taking `userId` from *me*. From the request body. Not from my session. From the body I control.

My gut said: *there's definitely something broken here.*

### Peeking Under the Hood

Here is the exact request my browser sent when I joined the group myself:

```http
POST /api/groups HTTP/2
Host: [REDACTED]
Cookie: [attacker session cookie]
X-Csrf-Token: [valid token]
Content-Type: application/json

{"groupId":2097,"userId":23899}
```

Let me break this down for you:

- `POST /api/groups` — this is the group subscribe endpoint. Join a group.
- `groupId: 2097` — the group I want to join.
- `userId: 23899` — who is joining. This is MY user ID. My own account.
- The session cookie and the CSRF token are mine too. I am logged in as the attacker, nothing special, no admin, no extra privileges.

So the question is simple. What happens if I keep everything the same — same session, same cookies, same token — and I change just that one number?

### The Exploit (Too Easy)

I changed only the `userId` to my victim account's ID, `23895`. Nothing else. Same group, same session, same everything:

```http
POST /api/groups HTTP/2
Host: [REDACTED]
Cookie: [attacker session cookie]
X-Csrf-Token: [valid token]
Content-Type: application/json

{"groupId":2097,"userId":23895}
```

And the server said:

```http
HTTP/2 200 OK
Content-Type: application/json; charset=utf-8

{"data":[{"id":2097,"userId":23895,"role":3}]}
```

**BOOM.** 200 OK. My victim account was now a member of group `2097`.

I logged in as the victim to check. Yep. There it was. Subscribed to a group the victim never joined, never asked to join, never even knew about. No email confirmation. No consent. No victim interaction at all.

I literally laughed out loud. It was that stupid.

One number. That's the whole vulnerability. The endpoint trusted the `userId` I sent in the body instead of asking the session "hey, who is actually logged in right now?"

![broken lock](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/idor-groups-broken-lock.jpg)

And the IDs are just plain sequential numbers — `23899`, `23895` — so you don't even need to guess hard. Any user, any group. Just change the number and send it.

### Wait, It Gets Worse — The Reverse Works Too

While I was still testing, I thought — okay, if I can force someone *into* a group, can I force them *out* of one too?

Same endpoint family, same trick, just a `DELETE` instead of a `POST`.

First, both my accounts joined the same group, `2097`. Then, logged in as the attacker, I captured my own legit leave-group request:

```http
DELETE /api/groups HTTP/2
Host: [REDACTED]
Cookie: [attacker session cookie]
X-Csrf-Token: [valid token]
Content-Type: application/json

{"groupId":2097,"userId":23899}
```

Then I changed only the `userId` again, to the victim's `23895`:

```http
DELETE /api/groups HTTP/2
Host: [REDACTED]
Cookie: [attacker session cookie]
X-Csrf-Token: [valid token]
Content-Type: application/json

{"groupId":2097,"userId":23895}
```

Response:

```http
HTTP/2 200 OK
Content-Type: application/json; charset=utf-8

{"data":[{"meta":{"version":"2.2.3","buildDate":"2025-08-25 05:37:19"}}]}
```

I logged in as the victim. Gone. Removed from group `2097`, without the victim doing anything at all.

So now I could add anyone to any group, and kick anyone out of any group. With a normal, low-privilege account. No admin needed, no other parameters, no elevated privileges. Just one changed number, twice.

### "But Hey Piyush, How Do You Even Know the Victim's userId?"

Good question. Fair doubt. Because the `userId` is the whole key here — if you can't find it, the bug is useless, right?

Wrong. The platform hands it to you itself. 😏

![user id](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/idor-groups-userid.jpg)

There is a Contact search on the platform. You type the victim's name, hit SEARCH, and the UI shows you… nothing special. No user ID anywhere on the screen.

But turn on Burp, and look at the *response* body of that same search request. The exact `userId` of that account is sitting right there in the response, even though the UI never shows it. All you need is the victim's email or name — which an attacker usually already knows.

And this is the whole point. One small exposure that looks like nothing at first sight — "oh, it's just an ID in a response" — becomes the key that unlocks the real impact. I didn't report that one separately, because on its own it gets marked as no-impact. But chained here, it means: pick any person, get their ID in seconds, and then add them to any group or throw them out of any group you want.

`FIND THE USERID --> CHANGE ONE NUMBER --> FORCE JOIN ANY GROUP --> FORCE REMOVE FROM ANY GROUP`

That's the full chain.

### The Proof (Because They Didn't Believe Me at First)

Now, you might be thinking "Maybe it's fake…" — a fair doubt. And honestly, the triage team thought something similar at first. They tried to reproduce it and couldn't — their test accounts weren't even getting the signup emails, and when they checked the victim's profile, nothing looked changed.

So I told them the two things that matter for reproducing this one:

1. Don't use temp-mail. Use a real verified mail, and follow the full signup flow, form to dashboard, exactly as shown in my PoC.
2. The `userId` and the `groupId` have to be *exactly* correct, and the user has to actually belong to that group. If either one is mismatched, you won't see the user in the group — that's just how the check works, and that's why it looked like nothing happened.

Then I sent them my final, full video PoC. Real accounts, real requests, start to finish, no cuts. After watching that, they validated it. Triaged. And the team fixed it.

I retested later, and the vulnerability was resolved — patched. I confirmed it myself and updated the retest status.

I stopped testing right after I confirmed the add, the remove, and the user ID chain. Two test accounts, both mine, nothing else touched.

## The Takeaway

- **Never** trust a `userId` (or any identity field) that comes from the request body. The session already knows who the user is — use that.
- **Never** do an ownership check on paper and skip it in code. If the endpoint changes *someone's* membership, it has to verify that someone is *you*.
- **Never** think a small leak is harmless. An ID hiding in a search response is the difference between "interesting" and "I can move any user anywhere."
- And if your IDs are plain sequential numbers, at least make sure the authorization check behind them is real — because predictable IDs plus no check is just an open door.

Stay curious, but stay ethical. And if you ever see a `userId` sitting in a request body, you know what to do 😉

— Someone who really should not have been able to move other people around like that
