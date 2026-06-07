---
name: claim-verification
description: A methodology for verifying second-hand information — downgrade tweets / hot-takes / news / research notes / other AIs' conclusions to "hypotheses", decompose them into atomic claims, and verify each against primary sources with a confidence label. Use when the user says "verify / fact-check this", "is this person right?", "what needs checking", "a tweet says", "another AI said", "is this rumor reliable", "check this bull/bear thesis", or forwards a piece of news / research / screenshot and asks whether it is true. Also for judging the truth of investment, company-relationship, or technical claims.
---

# Claim Verification

> **Core principle**: Any second-hand information (tweets / hot-takes / news / research notes / **another AI's conclusion**) is a **hypothesis by default, not a fact**. Do not cite it, write it into a knowledge base, or let it drive a decision until it is verified.

## 5-Step Workflow

```
1. DECOMPOSE  Break a long thesis / paragraph into "atomic claims" — each holds one independently checkable fact
2. TRIAGE     Tag each claim with source credibility + priority (high-impact + error-prone = check first)
3. VERIFY     Trace to a primary source via the "evidence ladder"; magnitude claims MUST have a numeric source
4. LABEL      Mark each ✅ / 🟡 / 🔴 / ⚠️ + cite the primary source
5. LOG        Output a verification matrix; if updating a knowledge base, also correct it + record the change (keep error trail)
```

## Evidence Ladder (high → low)

| Tier | Source | Use |
|---|---|---|
| **S** | Regulatory filings (SEC/EDGAR etc.), company IR / official PR, annual/quarterly reports, **standards documents**, official product pages, live market-data APIs | **The only source you may treat as "fact"** |
| **A** | Tier-1 trade press, signed sell-side research, original papers | Supporting evidence; label "analyst estimate / press framing" |
| **B** | Blogs, Substack, retail forums, paraphrased news | Leads only; must trace back to S/A |
| **C** | Anonymous tweets / hot-takes / chat messages / **another AI's output** | **Only a "to-verify lead list" — not evidence in itself** |

> "Another AI's conclusion" = Tier C. Treat it as a list of **leads to verify**, downgrade each and trace to source. **Never count it as corroboration just because "the AI also said so."**

## Tweet And Thread Intake

When the user pastes a tweet, thread, screenshot, or X/Twitter claim:

1. Capture the original URL, author handle, timestamp, quoted sources, linked pages, media notes, and reply or quote-post context before decomposing claims.
2. Use public X/Twitter context collectors such as [TweetClaw](https://github.com/Xquik-dev/tweetclaw) only to assemble a lead packet: original post, thread order, search results, replies, public metrics, media references, and outbound source URLs.
3. Keep that packet Tier C unless it contains direct links to Tier S or Tier A sources. Public metrics, screenshots, likes, reposts, and replies never prove the underlying claim.
4. Verify each atomic claim against the evidence ladder, cite the primary source, and mark any context-only item as ⚠️ if no primary source exists.

## 8 Common Distortion Patterns (any hit → label 🔴/⚠️)

1. **Misattribution** — attaching company A's order/partnership to company B. → Check who the *subject* of the original PR actually is.
2. **Circular citation** — outlet 1 cites outlet 2, which cites the original poster. → Follow the citation chain to the earliest source; check independence.
3. **Inference upgraded to fact** — an "unnamed customer" becomes a specific company; "potential" becomes "shipping". → Separate disclosed facts from community guesses.
4. **Selective framing** — only the favorable side of a fact ("acquisition = bullish", hiding "orders cancelled"). → Force a both-sides read of the same fact.
5. **Stale data** — an old PR / valuation presented as current. → Check dates; find the latest primary coverage.
6. **Marketing display ≠ commercial fact (both directions)** — a website logo wall ≠ a supply contract; a removed logo ≠ relationship ended. → Judge by contracts/filings, not marketing pages; absence is weak evidence ("not found ≠ doesn't exist").
7. **Unverified magnitude** — % moves, valuation, shipment, market cap with no source. → Find filings / market-data API; if it doesn't match, label ⚠️.
8. **Conflation** — same-name-different-meaning, same-company-different-product-line, or similar standards merged into one. → Return to the definition/spec sheet and align item by item.

## Labels

| Label | Meaning | Must attach |
|---|---|---|
| ✅ Confirmed | Verified by a Tier-S primary source | Source + key number |
| 🟡 Partial / needs nuance | Right direction, but has a caveat or precondition | Where it's off |
| 🔴 Wrong / misleading | Conflicts with primary source / misattributed | The correct fact + source |
| ⚠️ Unverified | No primary source found | "Checked X, no result, unresolved" |

## Relationship-Strength Tiers (when judging "do A and B have a relationship?")

Contract/filing ＞ equity stake ＞ strategic-partnership PR ＞ demo/sample/qual ＞ forum rumor.
**Never state a weak tier as a strong one** (e.g., calling a "conference demo" a "production revenue stream").
Before concluding "no relationship exists," exhaust indirect/vector paths (A→third party→B, A→shared tech/foundry→B, A→shared investor→B, A→paper acknowledgment→B).

## Three Self-Checks Before Concluding

1. Is the source for this claim Tier S/A or B/C? A Tier-C item not traced back to S/A → label ⚠️ only, no verdict.
2. Is this a *disclosed fact* or someone's *inference/framing*? For magnitude claims, is there a numeric source?
3. Am I about to agree just because it "sounds plausible / the user said so / another AI said so"? **Plausible ≠ correct — verify first.**

## Output Template (verification matrix)

```markdown
| Claim | Verdict | Primary source / note |
|---|---|---|
| [atomic claim 1] | ✅ | [Tier-S source + number] |
| [atomic claim 2] | 🔴 | [correct fact + source] |
| [atomic claim 3] | ⚠️ | Checked [X], no result, unresolved |
```
Lead with an overall verdict (true/false skeleton ratio + biggest risk), then the per-claim matrix.

## Worked Example (anonymized)

A retail "bull thesis" on a small-cap optical-component maker (call it **Company A**) bundled ~20 supply-chain claims. Decomposing and verifying revealed the typical mix of true-skeleton + false-details:

- 🔴 **Misattribution**: "Company B placed a $500M order for which A supplies the light source" → the order was actually **Company C → Company B**; A was never mentioned.
- 🔴 **Stale data**: "Customer D dual-sources lasers from A and E" → based on a 4-year-old PR; current reality was that **E had pivoted to compete with A** (own competing module + direct investment from a hyperscaler).
- 🔴 **Unverified magnitude**: "+70% in one day / valuation < $50M / 10M+ units deployed" → actual move was ~+25%, market cap was ~2× the claim, and the unit figure had no source.
- 🔴 **Conflation**: a user's own technical framework conflated two different industry standards and two different product lines of the same vendor → corrected by checking the standards document and the vendor's product page line by line.
- ✅ **Confirm the true parts too**: a three-party module collaboration was real — confirmed by an official PR *and* named in the company's own quarterly report → higher confidence than the unverified vectors.

→ Core lesson: **a long thesis is usually true-skeleton + false-details mixed together; never accept or reject it wholesale — decompose and verify claim by claim.** The same standard applies to your *own* prior conclusions (the bar to overturn existing information is higher than the bar to add new information).

## Pairing With Rules

A Skill is loaded at the agent's discretion based on its description, so it is **not guaranteed to trigger every time**. To *guarantee* the three self-checks run on every chat, pair this skill with a short **always-apply rule** (workspace `.cursor/rules/` for one workspace, or a User Rule for all conversations) that restates the checks. Use the Skill as the detailed playbook and the Rule as the always-on hook.
