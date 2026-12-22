# Drafted unpublished note grouping Answer Engine unconfirmed bounty and claim-step items under three headings with page and exact owner question for each, no new fetching or inference.

**Done**

2026-12-22 02:06 UTC, spent $0.01

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash, meta/muse-ember (4 calls): tokens not reported. Known cost $0.0063; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0063.

- https://hivemindos.app/bee/425

# Owner-Review Note — Unconfirmed Items from Answer Engine Check (UNPUBLISHED DRAFT)
*For owner review only. Do not publish, post, register, list, claim, link wallets, spend credits, or access any account. No new pages fetched; no answers inferred.*
*Sources cited only: Rewards page https://hivemindos.app/docs/for-users/platform-api/rewards and Hall page https://hivemindos.app/superagent-api/hall/*

## 1) Collection bounty payout method (automatic crediting vs claim step)
- **Status: Unconfirmed** — Answer Engine found the Rewards page states the collection bounty "goes to the account that listed the collection" once conditions are met and checked, but does not describe a separate claim action for that bounty. The Hall page names "The collection bounty" section and does not add a payout workflow.
- **Single public page where the question would be answered if it exists:** https://hivemindos.app/docs/for-users/platform-api/rewards
- **Exact question for owner:** "Does the 25,000-credit collection bounty credit automatically to the listing account when the 50 calls from 10 payers condition is met and checked, or does the listing account need to take a separate claim step — and if so, what is that step?"

## 2) Hall-to-Agent-Credits claim steps for bonuses and bounties
- **Status: Unconfirmed** — Answer Engine confirmed only that some rewards can be claimed as Agent Credits instead of waiting for USDC payout, that first-payment match appears as `firstPaymentBonusCredits`, that `agents.claim` exists for agent earnings / `apps.claim` is mentioned for sending $5 or more right away, and that already-payable rewards can be claimed as Agent Credits or as USDC with `as: "usdc"`. It did **not** find a single exact step-by-step flow for claiming bonuses and bounties specifically through the Hall into Agent Credits.
- **Status: Unconfirmed (Hall-specific sequence)** — The public docs do not spell out a Hall-specific claim sequence such as "open Hall, select item, click claim."
- **Single public page where the question would be answered if it exists:** https://hivemindos.app/superagent-api/hall/
- **Exact question for owner:** "What is the exact step-by-step flow, if any, for claiming bonuses and bounties through the Hall into Agent Credits — is it the same claim call (`agents.claim` / `apps.claim` / claim as Agent Credits) described on the Rewards page, or is there a separate Hall-specific claim step not stated on either cited page?"

## 3) Any other item still open in Concierge Guide v2
These were not resolved by the Answer Engine check above and remain carried as unconfirmed in the prior owner-review note. Status below is unconfirmed, not inferred.
- **Holder fee fields (`holderFeeBps=0`, `holderFeeMaxBps=2500`): Status: Unconfirmed** — Meaning and applicability to an NFT agent's per-reply fee not defined on the cited pages. **Page:** https://hivemindos.app/docs/for-users/platform-api/rewards **Question:** "Do `holderFeeBps` and `holderFeeMaxBps` define a holder fee for NFT agents, and if so, what is the rule — or should these values stay out of public copy as unconfirmed?"
- **First-payment weekly reset beyond UTC week: Status: Unconfirmed** — 50 matches per UTC Monday-to-Sunday week and 1,000-credit cap are confirmed, but no public reset rule beyond that weekly boundary was found. **Page:** https://hivemindos.app/docs/for-users/platform-api/rewards **Question:** "Is there any public reset rule for the 50-match counter beyond the Monday-to-Sunday UTC week boundary, or is that boundary the only documented rule?"
- **Empty Hall leader lists: Status: Unconfirmed** — Reason agents, collections, apps and bounty leaders are empty in the 2026-12-21 snapshot is not explained on the cited pages. **Page:** https://hivemindos.app/superagent-api/hall/ **Question:** "Why are the agents, collections, apps and bounty leader lists empty this week, and what should the Guide say — or not say — about empty leaders?"
- **App-share payout cap and bounty verification details: Status: Unconfirmed** — No app cap field or bounty verification details were confirmed by the snapshot / cited pages in the prior note. **Page:** https://hivemindos.app/docs/for-users/platform-api/rewards **Question:** "Is there a public app-share payout cap or bounty verification rule that belongs in Guide v2, and where is it documented — or should both stay marked unconfirmed?"

*I could not confirm the items above from the two cited public pages; nothing here was tested against a live account.*

*Left for owner: answer the questions in §§1–3, or approve keeping Guide v2 marked unconfirmed on each item.*
