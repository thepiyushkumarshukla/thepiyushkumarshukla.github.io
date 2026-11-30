---
layout: post
title: "US Government's Exposed Production Secrets"
date: 2026-11-30 08:00 +0530
categories: [Real-Life-Findings]
tags: [Real-Life-Findings]
image: /assets/us-gov-capitol-hero.jpg
---

# US Government's Exposed Production Secrets

What's up everyone. This one is the most sensitive thing I have ever found, so let me tell it properly.

I was testing a US government agency's website through their official vulnerability disclosure program. There was a subdomain that, at first glance, looked out of scope — the kind of host you would normally skip. But I didn't skip it. I opened the government's official VDP scope page and checked: that subdomain was listed there, in scope, fair game. Always read the scope before you judge a target. That one check is the whole reason this finding exists.

Then I tried the dumbest thing possible. I asked the server for its `.env` file.

### What Is a .env File, and Why It Matters

Every web app has secrets it needs to run: database passwords, API keys, the key that signs login tokens. Developers keep those in a file called `.env` — think of it as the app's personal diary, where it writes down every password it owns. That file is supposed to live only on the server, never served to the internet. It's like the diary is supposed to stay locked in the house.

This server had left the diary on the front porch. Anyone could walk up and read it.

### The Request

One request. No login, no cookie, no token, nothing.

```bash
curl -i https://<host>/.env
```

And the server answered:

```http
HTTP/1.1 200 OK
Content-Type: text/plain
```

Then it handed over the entire production environment file — every configuration variable and every secret, in plaintext.

### What Was Inside

This was not a test file with fake values. `ENVIRONMENT=production` was right there in the file. Here is what it contained — variable names only, because the values are secrets and I am not putting anyone's live credentials in a blog post (my report to the agency had the same treatment: names, values redacted).

**Database credentials** — the keys to the production database:

| Variable | Type | Purpose |
|---|---|---|
| DB_SERVER | Host:Port | AWS RDS SQL Server production instance |
| AFF_CUSTOMER_ADMIN_UID / AFF_CUSTOMER_ADMIN_PW | Username / Password | Administrative database account |
| AFF_SECURITY_UID / AFF_SECURITY_PW | Username / Password | Security database account |
| AFF_USER_UID / AFF_USER_PW | Username / Password | Standard user database account |
| REGRESSION_TESTER_UID / REGRESSION_TESTER_PW | Username / Password | Regression testing database account |
| XML_FEED_UID / XML_FEED_PW | Username / Password | XML feed service account |

Databases reachable with those credentials: customer, billing, Google, Mapping, Resource_Tracking, Stats, and system info.

**API keys and service credentials:**

| Variable | Purpose |
|---|---|
| ADMIN_API_KEY | Administrative API authentication key |
| MAP_KEY | Google Maps API key |
| ARTA_SERVICE_KEY | ARTA service authentication key |
| RECAPTCHA_SECRET_PROD | Google reCAPTCHA server-side secret |
| RECAPTCHA_SITEKEY_PROD | Google reCAPTCHA client-side site key |

**Authentication and cryptographic secrets:**

| Variable | Purpose |
|---|---|
| JWT_SECRET | JSON Web Token signing secret |
| EAUTH_CLIENT_SECRET | Government eAuth OAuth 2.0 client secret |
| EAUTH_CLIENT_ID | Government eAuth OAuth 2.0 client identifier |
| SERVER_KEY | Application encryption key |
| D9_VARIABLES (SERVER_KEY) | Secondary encryption key |

**Configuration details:**

| Variable | Value | Why it matters |
|---|---|---|
| ALLOW_NON_MFA_ADMIN | True | Multi-factor authentication is disabled for administrative accounts |
| EMAIL_SERVER | 172.16.9.9:8025 | Internal SMTP server (private RFC 1918 address) |
| ENVIRONMENT | production | Confirms this is the live production system |

Read that first config line again: `ALLOW_NON_MFA_ADMIN=True`. Admin accounts on a government production system, with multi-factor authentication switched off. The file didn't just leak secrets — it told you the front door had no second lock either.

![Server room corridor with rows of rack servers](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/server-room.jpg)

### Why This Is a CVSS 10.0

A CVSS 10.0 is the maximum possible score — network-accessible, no privileges needed, no user interaction, and total impact on confidentiality, integrity, and availability. Here is what that actually means in plain language:

1. **Full production database compromise.** Those database credentials open the production RDS instance. Read, write, delete — all of it. Personally identifiable information, financial data, sensitive government records. Arbitrary SQL commands, which can lead to operating-system-level compromise of the database server itself.
2. **Administrative API takeover.** The admin API key authenticates to administrative API endpoints. Combined with MFA being disabled, that is full administrative control without a second factor. Modify or delete application data, create or modify service accounts, alter system configuration.
3. **Authentication bypass via JWT forgery.** The leaked `JWT_SECRET` lets an attacker forge JSON Web Tokens with arbitrary claims. If the application uses JWT-based session management, an attacker can impersonate any user, including administrators, bypassing authentication entirely.
4. **OAuth 2.0 impersonation.** The eAuth client secret can be used to obtain access tokens on behalf of the registered application. Combined with redirect URL manipulation, that can hijack user sessions and steal profile information.
5. **Financial abuse of Google Maps APIs.** The Maps key can be used to make unlimited requests to Google's Maps APIs, running up charges for the key owner and degrading the service for legitimate users.
6. **reCAPTCHA bypass and relay attacks.** The leaked reCAPTCHA secret is used server-side to verify reCAPTCHA responses. It enables relay attacks if the validation logic is flawed and lets bots bypass protections.
7. **Encryption key compromise.** The leaked server keys are used for data encryption. With them, an attacker can decrypt sensitive fields stored in the database and data transmitted between services.
8. **Internal network reconnaissance.** The internal SMTP server address reveals private network topology that helps an attacker plan lateral movement.

And one more thing worth saying clearly: no leaked credentials were used or tested against any production system. The impact above is based on the nature of the exposed material, not on anything I did with it. Finding the file and reading its variable names was enough.

### And Then I Found One More Bug on the Same Site

While I was reporting the `.env`, I kept looking at the same host — and found a local file read. The application accepts absolute Windows paths in the URL, followed by a `?raw` parameter, and returns the contents of the local file. No authentication, again.

```http
GET /C:/WINDOWS/win.ini?raw HTTP/1.1
GET /C:/WINDOWS/System32/drivers/etc/hosts?raw HTTP/1.1
GET /C:/WINDOWS/System32/drivers/etc/hosts.sam?raw HTTP/1.1
GET /C:/WINDOWS/System32/drivers/etc/protocols?raw HTTP/1.1
GET /C:/WINDOWS/System32/drivers/etc/services?raw HTTP/1.1
GET /C:/WINDOWS/System32/inetsrv/config/schema/ASPNET_schema.xml?raw HTTP/1.1
GET /C:/WINDOWS/debug/NetSetup.log?raw HTTP/1.1
GET /C:/WINDOWS/Debug/NetSetup.log?raw HTTP/1.1
GET /C:/WINDOWS/WindowsUpdate.log?raw HTTP/1.1
```

Every one of those returned HTTP 200 with the file contents. `win.ini`, the hosts file, service configs, IIS schema files, setup logs — the server was reading its own operating system files and handing them to anyone who asked, just because the path ended in `?raw`.

Two critical bugs, one host, one week. The `.env` alone was a 10.0.

### The Timeline

- **10 Sep 2026** — I submitted the `.env` report with a full narrated video PoC. In the same message I explained the scope question: the host looks out of scope at first sight, but the official VDP scope page lists it, so it is in scope.
- **10 Sep 2026** — Bugcrowd validated the report the same evening, confirmed it was reproducible, and marked it Triaged. The submission went through the expedited triage route.
- **11 Sep 2026** — I reported the local file read on the same website as a follow-up.
- **18 Sep 2026** — the `.env` submission was marked Resolved and closed.

Eight days from a public file full of production secrets to resolved. That is how fast a critical report should move — and to the agency's credit, it did.

![Bank vault door standing open in a dark room](https://raw.githubusercontent.com/thepiyushkumarshukla/thepiyushkumarshukla.github.io/refs/heads/main/assets/open-vault.jpg)

### The Fix

- **Remove the `.env` file from the web-accessible directory.** The file must not be served by any route, ever. A web application firewall rule blocking requests to sensitive file paths (`.env`, `.git/config`, `backup.zip`, and similar) is the quick win.
- **Rotate all exposed credentials immediately.** All database usernames and passwords, the admin API key, the Maps API key, the JWT secret, the eAuth client secret, the reCAPTCHA secret, the server keys.
- **Audit access logs** for the database, API, and eAuth services to identify any unauthorized use of the leaked credentials.
- **Enable multi-factor authentication for all administrative accounts** and set `ALLOW_NON_MFA_ADMIN` to False.
- **Implement secrets management** using a dedicated vault (for example, AWS Secrets Manager or HashiCorp Vault) instead of plaintext `.env` files.
- **Restrict the Google Maps API key** by HTTP referrer or IP address so it cannot be used from anywhere on the internet.
- **Implement a secure deployment pipeline** to ensure environment files are never accidentally committed to the web root.
- **Conduct a security review** of all web-accessible directories for other exposed sensitive files.
- **Block the `?raw` file-read path** the same way — the server must never map a URL parameter to a local filesystem path.

## The Takeaway

- **A `.env` file on the internet is not a misconfiguration — it is the whole castle handed over.** Database, API keys, token-signing secrets, encryption keys, all in one unauthenticated GET.
- **Scope is a document, not a feeling.** A host that "looks" out of scope can be in scope. Read the official scope page before you skip a target — and before you dismiss someone else's report.
- **One finding is rarely the whole story.** The same host that served its `.env` also served its own operating system files. When a target is this careless in one place, keep looking.
- **Secrets belong in a vault, not in a file the web server can serve.** If your deployment can put a plaintext secrets file in the document root, your deployment pipeline is the vulnerability.

> "Three may keep a secret, if two of them are dead."
> — Benjamin Franklin

A `.env` file the whole internet can read was never a secret at all — it was a public announcement wearing a password's clothes.
