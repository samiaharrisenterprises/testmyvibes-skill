---
name: testmyvibes
description: Run end-to-end browser tests against a deployed URL via TestMyVibes (TMV). Use when the user asks to e2e-test a flow, smoke-test a deploy, verify a signup/auth/checkout flow in a real browser, debug a "click does nothing" issue, or use TMV. Drives the fix-test-retest loop via the testmyvibes MCP server.
---

# TestMyVibes (TMV) — end-to-end browser testing

TMV runs a headless Chromium driven by a vision model against any URL, fills forms, clicks, reads emails, and reports back a structured artifact (`actionTrail`, `consoleErrors`, `failedRequests`, `bugs[]`) that you can act on. It's the right tool for "did my change actually work in a browser?" — not for unit tests, lint, type checks, or pure backend integration.

## First move: load the canonical guide

The guide in this skill is a quick reference. The authoritative playbook lives in TMV's repo and is served two ways:

1. **MCP path (preferred):** if a `testmyvibes` MCP server is registered in this project (check `.mcp.json` or `.claude/mcp.json`), call its `get_integration_guide` tool first. That returns the up-to-date doc.
2. **HTTP fallback:** otherwise fetch `https://testmyvibes.com/docs/coding-agents` via WebFetch.

If the project has no TMV MCP and you need to test, tell the user — they may want to register the MCP server before you proceed (config snippet is in the integration guide).

## The fix-test-retest loop

Five MCP calls. Memorize this shape.

```
1. submit_test({
     url,                  // page where the flow starts (apex for SSO flows)
     description,          // plain-English summary
     runner: "ai",         // default; "human" only when you need UX judgment
     goal,                 // EXPLICIT stop condition, e.g. "Reach URL containing /dashboard"
     agentInstructions,    // verbatim step-by-step with EXACT field values
     useTestInbox: true,   // provisions a per-job inbox for OTP/verify flows
     projectLabel,         // audit tag, e.g. "myvipfantasy-claude"
   })  → { jobId, ... }

2. get_test_status({jobId})           # poll ~30s until "completed"

3. get_test_results({jobId})          # the diagnostic dump

4. <fix bugs in code, push to deployment>

5. retest_job({jobId})                # re-runs SAME test against new deploy
                                      # preserves prior report for diff
   → loop back to step 2
```

`retest_job` is the killer step — same URL, goal, prompt, inbox config, but fresh run. Compare new `actionTrail` to the old one to confirm the fix landed.

## Writing prompts that produce useful reports

A good `submit_test` has three things. Skip any of these and the report degrades to "ran out of steps" or hallucinated bugs.

1. **One flow per test.** Sign up OR checkout OR profile-edit — never bundled. Submit separate jobs for separate flows.

2. **A concrete `goal` with a stop condition.** Bad: "test the signup". Good: "Reach a URL containing /dashboard, then call done". Without a stop condition the agent burns its step budget exploring.

3. **Exact field values in `agentInstructions`.** Pin them. Bad: "fill out the form". Good: `Type "QA Tester" into Name; type the inbox email I gave you into Email; check the terms checkbox; click "Send my code".` If you don't pin values the model invents them and the test stops being reproducible.

For OTP / email-verify flows set `useTestInbox: true` — TMV provisions `<jobid>-<random>@inbox.testmyvibes.com`, the agent uses it for any email field, and `wait_for_email` blocks until the message arrives.

## Reading reports like a fixer

When `get_test_results` returns, the fields ranked by trustworthiness:

- **`actionTrail`** — **ground truth.** What the puppeteer driver actually did + what it observed in each screenshot. When `bugs[]` and `actionTrail` disagree, trust the trail.
- **`consoleErrors`** — **where root causes hide.** Real example: TMV's `bugs[]` said "click does nothing" on an NVC signup; `consoleErrors` showed `Uncaught SyntaxError: missing ) after argument list` from `/sdk/track.js` — that was the real bug, would never have been findable from the visual report alone.
- **`failedRequests`** — what didn't fire. No email arrived? Look for the missing POST to `/api/auth/otp/request`. CORS issues? Check `(redirected from X)` annotations.
- **`bugs[]`** — **treat as a hint, not a verdict.** Model's diagnosis from screenshots; can hallucinate.
- **`healthScore`** — self-assessment, heuristic only. A 75 on a totally failed test is possible.

## Gotchas worth knowing before they bite

- **Tests are non-deterministic.** Same job, same site, different runs can produce different reports. For CI: either 3-run consensus, or write narrower goals (more specific = more stable).
- **Same-origin nav restriction.** For cross-subdomain SSO (apex → passport.x → apex) the agent must CLICK links; explicit `navigate` to a different origin is blocked. Start tests at the apex domain so initialization runs.
- **Inboxes are ephemeral, reports are persistent.** `actionTrail` / screenshots stay in DB+Spaces; the test inbox is cleaned up on completion. Email debug after the fact = retest.
- **Vision model is GPT-4o.** Standard forms are easy. Canvas, drag-drop, custom dropdowns, infinite scroll = harder. Not a substitute for Playwright when you need pixel-perfect repro.
- **Paradise-portfolio sites need pm-shield bypass.** TMV runs from DigitalOcean IPs that pm-shield rejects via DNSBL. Paradise sites accept an `x-tmv-shield-bypass` token; other bot-defense systems (Cloudflare Turnstile, etc.) need their own allowlist for TMV's egress.
- **Credits.** Non-staff accounts bill per test (~1-2 credits for signup, ~3-5 for multi-page with email waits). `retest_job` deducts again. For Tony's portfolio: staff key + `internalTestDomains` allowlist = free testing against listed domains (paradisemodern.com, newvibecity.com, myvipfantasy.com, sexpatible.com, etc.); other domains still bill. Use `whoami({targetUrl})` to confirm `billingPreviewForTarget.billingMode` before running.

## When NOT to reach for TMV

- Unit tests → vitest/jest/normal dev loop
- Type or lint checks → tsc/eslint
- Pure backend integration → httpie/supertest
- Pixel-perfect visual regression → TMV captures screenshots but doesn't diff them yet
- Load testing → TMV is one browser at a time
- Mobile-specific rendering bugs → TMV is 1280x800 desktop Chromium

## HTTP fallback (no MCP)

Every MCP tool has an equivalent HTTP endpoint with `Authorization: Bearer <api-key>`:

| MCP tool             | HTTP                              |
|----------------------|-----------------------------------|
| `submit_test`        | `POST /v1/jobs`                   |
| `get_test_status`    | `GET /v1/jobs/:id`                |
| `get_test_results`   | `GET /v1/jobs/:id/results`        |
| `retest_job`         | `POST /v1/jobs/:id/retest`        |
| `get_credit_balance` | `GET /v1/billing/balance`         |

Same rate limits and credit deductions as the MCP path.
