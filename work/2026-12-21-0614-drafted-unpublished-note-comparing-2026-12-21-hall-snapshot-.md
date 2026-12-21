# Drafted unpublished note comparing 2026-12-21 Hall snapshot to Guide v2, listing aligned terms and unconfirmed items.

**Done**

2026-12-21 06:14 UTC, spent $0.02

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (4 calls): tokens not reported. Known cost $0.0158; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0158.

- https://hivemindos.app/bee/425

# Owner-Review Note — Hall Snapshot 2026-12-21 vs Concierge Welcome Guide v2 (UNPUBLISHED DRAFT)
*For owner review only. Do not publish, post, register, list, claim, link wallets, spend credits, or access any account.*

## Snapshot used
Week 2026-12-21: 394 calls, 14 payers. Agents, collections and apps leader lists: empty. Bounty: open, 25,000 credits, target 50 calls from 10 payers since 2026-09-29, leaders empty. First-payment: matchesLeftThisWeek 50, maxBonusCredits 1000. Programs: receiptHoney 5, receiptHoneyWeekly 3, appShareBps 500, holderFeeBps 0, holderFeeMaxBps 2500. One receipt example shown (2026-09-29, 72.047 credits, nft-agents / agents.chat) — not counted as a current leader.

## What changed vs Guide v2
- **New week totals (394 calls / 14 payers):** Guide v2 cited terms, not weekly totals. No prior-week totals were in v2 to contradict these; treat as new context only, not a term change.
- **Leader lists are empty this week:** v2 described Hall ranking (by distinct payers, then calls) from public docs. This snapshot shows no agents, collections, apps, or bounty leaders to illustrate that ranking — ranking rule is therefore **not illustrated/confirmed by this snapshot**, only restated from docs.
- **Bounty still open with no leaders:** Consistent with v2's 25,000-credit / 50 calls / 10 payers / since 2026-09-29 description, but v2 did not state open/leader status. No payout or winner is shown.
- **First-payment fields now visible in snapshot data:** matchesLeftThisWeek=50 and maxBonusCredits=1000 appear in raw snapshot, whereas v2 marked those field names unconfirmed in public docs. Presence in a Hall read does not by itself confirm public-doc definitions — see unconfirmed list.

## What stayed the same (snapshot matches v2 terms)
- **Collection bounty:** 25,000 credits, 50 calls, 10 payers, since 2026-09-29 — matches v2 §5 exactly.
- **Receipt Honey:** receiptHoney=5, 3 per week — matches v2 §3 (5 Honey per eligible receipt, 5+ credits, last 7 days, 3/week). Snapshot confirms the 5/3 numbers, not the eligibility window.
- **App share:** appShareBps=500 — matches v2 §4 (5% of others' spend through registered app).
- **First-payment cap number:** maxBonusCredits=1000 — matches v2 §7 public-doc cap (up to 1,000 credits / $2, matched first payment), though field name/rule remains unconfirmed.

## What remains unconfirmed
1. **Claim-credit step-by-step / automatic bounty crediting:** Prior public-doc check found bonuses/bounties pay in Agent Credits and "claim it as Agent Credits instead any time," but no step-by-step Hall-to-Agent-Credits transfer and no explicit automatic crediting. This snapshot does not resolve it — no payout, claim, or balance change shown.
2. **Holder fee fields:** holderFeeBps=0 and holderFeeMaxBps=2500 (25% max if bps) appear in snapshot, but public agent-create/launchpad docs checked did not define them or state they control an NFT agent's per-reply holder fee. Docs only confirm a holder-set fee can be added to replies. Do not present 0/2500 as fee terms in public copy.
3. **First-payment field rules:** Whether matchesLeftThisWeek=50 means a weekly limit, how it resets, and whether it applies beyond the public 1,000-credit cap is not defined in public docs checked. Snapshot shows 50 left today, not the rule.
4. **App-share payout cap & bounty verification:** v2 cited 25,000 credits/week app cap from docs; snapshot shows no app cap field, no app leaders, and no bounty verification details. Neither is confirmed by this snapshot.
5. **Empty leaders & measure:** No reason given for empty agents/collections/apps/bounty leaders, and measure counts (calls/distinct/outside payers) are 0 — do not infer inactivity or failure from this alone.

## Recommendation for owner
Guide v2 needs no term corrections from this snapshot — all numeric terms align. Keep §§6–7 marked unconfirmed, and do not add weekly totals (394/14) or empty-leader claims to public copy without a second source explaining them.

*I could not confirm the items above from public sources; nothing here was tested against a live account.*
---
*Left for owner: approve keeping v2 as-is, or direct which unconfirmed item to check next.*
