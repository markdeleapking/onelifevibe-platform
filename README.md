# OneLifeVibe Platform

**One account across a network of independent websites, with a gateway that lets AI assistants act on a person's behalf.**

[Live site](https://onelifevibe.com) · [Three minute film](https://youtu.be/BFIfedtOuqM) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![OneLifeVibe home page](screenshots/desktop.png)

## The problem

I run a family of independent products: giving, family organising, job loss support, a public debate chamber, stories, astrology and more. Each one has its own database, deploy and brand. People should not need a separate account for each, and AI assistants should be able to work across them without a pile of separate integrations.

## What I built

- **Single sign-on for every site.** One OpenID Connect identity provider (Keycloak) with a shared "Sign in with OneLifeVibe" module that every site embeds. Sites keep their own users table and link it to the shared identity.
- **An MCP gateway for AI assistants.** A single Model Context Protocol endpoint exposes tools from every site. Assistants connect with OAuth, and the gateway swaps their token for a site-scoped one (RFC 8693 token exchange) before calling a site.
- **OneLifeVibe Connect.** A connector per site, installable in PersonalAgent and other apps, with two-way events. Sites publish events such as "a gift was received" and subscribers get signed deliveries with retries.
- **Discovery for agents.** `llms.txt`, an MCP server card, Agent Skills discovery files and read-only WebMCP tools on the hub pages, so assistants can find what is available without scraping.
- **MCP Apps.** Tools can return an interactive panel that renders inside the assistant, built as one self-contained view with no network access of its own.
- **Connected apps page.** People can see and revoke every app that has access to their account. Revoking is enforced at the gateway.

## Watch it

A three minute film on how one account works across every site.

<a href="https://youtu.be/BFIfedtOuqM"><img src="screenshots/film.jpg" alt="OneLifeVibe film on YouTube" width="640"></a>

## Architecture

```mermaid
flowchart LR
  A[AI assistant] -- OAuth + MCP --> G[Gateway<br/>Cloudflare Worker]
  U[Person in a browser] --> H[Hub site]
  H -- OIDC --> I[Identity provider<br/>Keycloak]
  G -- token exchange --> I
  G -- site-scoped token --> S1[Site A]
  G --> S2[Site B]
  G --> S3[Site C]
  S1 -- signed events --> F[Connect event fabric]
  S2 --> F
  F -- signed deliveries --> P[PersonalAgent and other apps]
```

## Engineering highlights

- **JWT verification with WebCrypto only** (RS256, PS256 and ES256) inside the Worker, with no third-party crypto library.
- **Signed events, both directions.** HMAC for site-to-hub and ES256 for hub-to-subscriber, with a short replay window. Sites write to a local outbox first, so an event is never lost if the hub is briefly unreachable.
- **Same kit everywhere.** The connector kit ships in TypeScript and PHP and is kept byte-identical across sites, checked by hash.
- **Fail closed.** If an app is revoked or uninstalled the gateway refuses the call, even on paths that skip the newer checks.
- **End to end probes.** A cross-repo test runs the hub and a subscriber in one process, and live probes walk the full link, install, call and revoke journey in production.
- **Security headers and CSP** set at the edge on every response, with HTTPS redirects and short edge caching for status endpoints.

## Stack

Cloudflare Workers, D1 and KV · Keycloak (OIDC, dynamic client registration with a trusted host list) · Model Context Protocol · TypeScript, JavaScript and PHP · Node test runner and Playwright

## Screens

<p>
  <img src="screenshots/mobile.png" alt="OneLifeVibe on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
