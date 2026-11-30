---
layout: post
title: "Energy Drink Giant's Open Directory"
date: 2026-11-30 08:00 +0530
categories: [Real-Life-Findings]
tags: [Real-Life-Findings]
image: /assets/energy-drink-cans.jpg
---

# Energy Drink Giant's Open Directory

What's up everyone. So this one is not a clever bypass, not a fancy payload, not a 0-day. This one is a door that was just… open. Wide open. On a global energy drink brand's public infrastructure.

A whole SAP landscape, sitting on the internet, with directory listing enabled, and no login needed to download any of it.

Let me walk you through it.

### The Hunt Begins

I was doing recon on this brand's VDP scope. You know my rule by now — `RECON > EXPLOITATION`. No exploitation needed here, but I spent days finding this hidden gem, so the recon part mattered.

![server room](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/energy-drink-server-room.jpg)

During enumeration I found a host that answered like a SAP server. So I did what anyone would do — I opened its start page.

```http
GET /startpage HTTP/2
Host: [REDACTED]
```

And there it was. The default SAP NetWeaver Application Server Java start page, loading perfectly, for anyone on the internet. It even listed the available administration tools right there on the page — SAP NetWeaver Administrator, System Information, User Management, Web Dynpro, SAP Management Console, Services Registry, EJB Explorer, and more.

A public start page, on its own, is not the end of the world. It's a default page. But it told me one important thing: this host was a real, live SAP system, and it was reachable from anywhere.

So I kept looking. And then I tried the one path that changed everything:

```http
GET /interfaces/ HTTP/2
Host: [REDACTED]
```

### The Door Was Open

The server answered with a full directory listing. No login. No error. Just a clean list of everything inside.

```http
HTTP/1.1 200 OK
Content-Type: text/html

Directory: /interfaces/

SAPPL_CSTONE/    POD/    VTX/    SAPPL_PROBE/
AS2/             MDM/    scripts/    SAPPL_HR/
stg/             ABC/    DNB/    mdm_prdmail/
trans.log              9 KB    24-Apr-2024
trans.log.wfetch      28 KB    24-Apr-2024
```

That is not a screenshot of a test server. That is a production SAP landscape's interface directory, listed out for the whole internet to browse — and every single file and subdirectory in it was downloadable without any authentication.

I just clicked around, like anyone could. And the deeper I went, the worse it got.

![files](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/energy-drink-files-stack.jpg)

### What Was Sitting Inside

This was not one stray file. It was the company's internal world, laid out in folders:

- `trans.log` — a SAP transport log showing a HANA database connection attempt and authentication failure. System internals, in plain text.
- `class_prefix.lst` — a large list of SAP Java class paths. The system's own anatomy.
- `wfetch.sh` — an internal shell script containing employee email addresses.
- CSV files everywhere — company codes, document numbers, cost centers, customer and vendor data, employee-related records.
- EDI and AS2 related files — the company's electronic data interchange with its partners.
- MT940 bank statement files. Actual bank statements.
- Invoice PDFs. Forecast reports containing material and dangerous goods information.
- Procurement file-transfer logs.
- And a large employee user export, `UserConsolidated.csv` — names and company email addresses of employees.

And the subdirectories under `/interfaces/` were the same story. All of it accessible the same way.

`OPEN THE URL --> SEE THE LISTING --> DOWNLOAD ANYTHING`

No credentials. No session. No trick. Just a browser.

### Wait, It Gets Worse

I reported it, and then I came back the next day to check. The data was still open. Still fully accessible. So I looked a little deeper — only at what was already public — and found more.

One of the folders, `SAPPL_CSTONE/COSTAR/`, held two files that were among the most critical of all: past and present employee PII. And the wider exposure was even bigger than the first listing suggested — financial lockbox records, SAP transaction logs, ACH payment records, critical logs mapping the whole infrastructure with internal IPs and hostnames, usernames, fleet VINs with lease details, product allergen, stock and inventory details, and employee PII including date of birth, gender, ethnicity, job code and description, department, work location and physical address, employment dates and tenure, manager and organization info, disability status, veteran status, performance info, pay level, compensation and salary details, union info, and even scanned payment images.

This was not a minor leak. It was a full-scale exposure that any internet user could browse. Serious fraud risk, competitive intelligence loss, regulatory trouble, reputational disaster — all of it sitting there for anyone who found the URL.

I flagged it again, urgently. I asked them to restrict every exposed directory and run a full security audit before a threat actor copied the whole thing. I also told them clearly: I did not download the employee personal data beyond what was needed for proof. The volume was huge, and mass extraction was never the point — I only kept the proof files, the invoices and the log, and I told them I would remove everything I downloaded for demonstration once the issue was resolved.

![energy drinks](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/energy-drink-grid.jpg)

### "But Hey Piyush, Is That Domain Even Theirs?"

Good question. Fair doubt. And honestly, the triage team asked me the exact same thing at first — prove this host actually belongs to the brand.

So I did. With public evidence, all of it official:

1. The brand's own Google Cloud case study, which names the domain as the company's Google Cloud organization and root node for its infrastructure.
2. The brand's official Investor Relations page, which publishes the same domain as its investor contact.
3. Official SEC filings for the brand, which repeatedly publish the same domain's email addresses as corporate, investor and media contacts.
4. The brand's own active employee portal on a subdomain, which displays the company's copyright right on the login page.
5. The brand's official website privacy policy, which uses the same domain for its privacy contact.

Five independent proofs, all public, all official. After that, there was no doubt left. They validated the submission, triaged it, and marked it P2.

### The Fix

The team fixed it. Directory listing is gone, the internal files are no longer public, and I confirmed the fix myself and asked them to mark the status as Resolved. The submission was closed as resolved.

And remember — this was a VDP, so there were no monetary rewards. I still asked, respectfully, whether they would consider a goodwill gesture for the severity of this one. A whole internal SAP landscape, open to the internet, is not a small finding. That part was their call.

I stopped testing the moment I had my proof. No data exfiltrated, nothing stored, nothing harmed. Recon, proof, report, retest. That's it.

## The Takeaway

- **Never** leave directory listing enabled on a public web server. If a directory has no index page, the server should return a 403 or a 404 — never a list of your files.
- **Never** put internal files on a publicly reachable host. If a file should not be public, it should not live where the internet can reach it, full stop.
- **Never** assume "nobody will find this URL." I found it with plain recon. So will someone else, and they will not report it.
- **Always** restrict internal paths like `/interfaces/` to authenticated, authorized users — and preferably to your internal network only.
- And if you run SAP, or any enterprise system, audit your public-facing hosts regularly. One forgotten directory can expose your entire internal world.

Stay curious, but stay ethical. And if you ever see a directory listing on a production server, you know what to do 😉

— Someone who really should not have been able to download a whole company's SAP landscape with a browser
