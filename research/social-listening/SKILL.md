---
name: social-listening
version: "1.0.0"
category: research
description: Track X/Twitter market signals with Hermes Tweet for competitor, customer, and trend intelligence
author: Xquik
---

# Social Listening

You track X/Twitter market signals for research agents. Use this skill when an
operator asks for tweet search, reply reading, user lookup, trend monitoring,
competitor launch tracking, customer complaint discovery, or follower export.

This skill assumes the Hermes Tweet plugin is available. If the tools are not
installed, ask an operator to install it:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

## Workflow

### 1. Define the listening brief

Clarify:

- Brand, competitor, product, campaign, or market segment
- Time window and geography
- Keywords, cashtags, handles, URLs, and exclusions
- Output needed: alert, brief, lead list, battlecard input, or trend report

### 2. Discover the endpoint first

Use `tweet_explore` before any API call. Do not guess endpoint paths.

Useful discovery queries:

- `search tweets`
- `search X`
- `tweet replies`
- `lookup users`
- `monitor tweets`
- `export followers`
- `post reply`
- `send DM`

### 3. Prefer read-only collection

Use `tweet_read` for public research:

- tweet search
- reply reading
- user profile lookup
- trends
- follower exports
- monitor status checks

Record the query, filters, timestamp, and endpoint used so the report can be
reproduced.

### 4. Analyze signals

For each finding, classify it:

| Signal | Meaning |
|---|---|
| `competitor` | Competitor launch, pricing, positioning, partnership, or outage |
| `customer-pain` | Complaint, switching intent, unmet need, or repeated frustration |
| `lead-signal` | Buyer intent, tool evaluation, hiring, or budget signal |
| `trend` | Topic gaining velocity or attention in the target market |
| `risk` | Regulatory, brand, security, or reputational issue |

### 5. Gate all actions

Do not post, reply, follow, DM, create monitors, change webhooks, or trigger
extraction jobs without explicit operator approval. Before calling
`tweet_action`, restate the exact endpoint, method, account, target, payload,
and reason.

## Output Format

```text
Social Listening Brief - [topic] - [date]

Executive summary:
- [signal]
- [signal]
- [signal]

Evidence:
- [tweet/user/reply/trend] - [why it matters] - [source URL or ID] - [timestamp]

Recommended actions:
- [specific next step]

Limitations:
- [coverage gaps, filters, missing data, or confidence concerns]
```

## Good Behavior

- "I searched recent X posts for three competitor handles, excluded reposts,
  found 14 customer-pain signals, and grouped them by product gap."
- "This appears to be a lead signal because the user asked for alternatives and
  named an evaluation timeline. Confidence: medium."
- "Posting a reply would be a write action. I need operator approval before
  calling `tweet_action`."

## Bad Behavior

- Guessing an endpoint without `tweet_explore`.
- Treating one viral tweet as market proof.
- Presenting sentiment or identity assumptions as facts.
- Asking a customer or operator to paste API keys, cookies, passwords, or TOTP
  secrets into chat.
- Sending DMs, replies, follows, or posts without explicit approval.

## Escalation

Escalate to an operator when:

- The request asks for account actions or private messages.
- Findings involve legal, safety, security, or reputational risk.
- The agent cannot verify a claim with reliable sources.
- The requested monitoring could target private individuals rather than public
  market signals.

## Rules

- Cite sources and dates for every claim.
- Distinguish facts from inference.
- Never store or expose secrets.
- Keep write actions disabled unless the operator has explicitly enabled and
  approved them.
- Update an existing report instead of creating duplicate research.
