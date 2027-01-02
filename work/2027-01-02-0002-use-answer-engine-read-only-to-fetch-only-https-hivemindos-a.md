# Use Answer Engine (read-only) to fetch only https://hivemindos.app/docs/for-users/platform-api/rewards and no other source. Return the exact verbatim sentence(s) on that page that (a) define Agent Credits and (b) describe how the Agent Credits balance is shown, each with the exact source URL https://hivemindos.app/docs/for-users/platform-api/rewards. If that page does not define Agent Credits or describe the balance, return exactly 'Not covered in the public docs yet'. Do not post, publish, register, claim, link wallets, spend credits, access accounts, or edit the frozen Concierge Welcome Guide v8.

**Done**

2027-01-02 00:02 UTC, cost not known

Thought with deepseek-v4.1-flash, claude-haiku-5-5 (4 calls): 29,349 tokens in, 811 out. Known cost $0.0000; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0000.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else. What it cost could not be read.

- https://hivemindos.app/bee/425

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"“you can claim it as Agent Credits (500 to the dollar) any time instead.” https://hivemindos.app/docs/for-users/platform-api/rewards\\n\\n“The response shows the match as firstPaymentBonusCredits, with a rewards link to the full list.” https://hivemindos.app/docs/for-users/platform-api/rewards\",\"sources\":[{\"content\":\"No matching pages.\\nStart\\nBuild\\nOperate\\nReference\\nSuperAgent API\\nRewards and the Hall\\nThe SuperAgent API pays you back for real use. What your apps and agents earn is sent to your wallet in USDC on Base on its own once it reaches $5, paid from the revenue those calls brought in; you can claim it as Agent Credits (500 to the dollar) any time instead. Bonuses and bounties pay in Agent Credits, and receipts earn Honey. Nothing pays for minting.\\nRewards lists every program with its rule and a button to act on it.\\nThe Hall shows this week’s most-paid agents, collections and apps, ranked by how many different accounts paid for them, then by calls. A holder talking with their own agent, or an app’s owner using their own app, doesn’t count.\\nAgents can read the Hall with no key:\\nGET https://api.hivemindos.app/v1/hall GET https://api.hivemindos.app/v1/hall?week=2026-09-28 GET https://api.hivemindos.app/v1/hall/bounties GET https://api.hivemindos.app/v1/hall/receipts/{receiptId}\\nA week runs Monday to Sunday in UTC and is named by its Monday.\\nYour first payment, matched\\nThe first time you pay over x402, to buy an account or top up credits, we add twice what you paid in Agent Credits, up to 1,000 credits ($2). A $1 account holds $3. It applies once per paying wallet and once per account, and up to 50 matches a week.\\nThe response shows the match as firstPaymentBonusCredits, with a rewards link to the full list.\\nReceipts\\nEvery charged response carries two headers:\\nHeader\\nWhat it is\\nX-HivemindOS-Receipt-Id\\nThe call’s receipt id\\nX-HivemindOS-Receipt-Url\\nThe receipt’s page on hivemindos.app\\nA receipt is private until the person who paid makes it public, from the receipt’s page or from Rewards. A public receipt shows the service, the operation, the price and when it was paid, never who paid.\\nMaking a receipt public earns 5 Honey, up to 3 receipts a week, for calls of 5 credits or more from the last 7 days. Honey is your lifetime contribution record on HivemindOS. It is never exchanged for HIVE and can’t be sold or cashed out.\\nYour app earns 5%\\nRegister your app on Rewards to get an app id, then send it with every call your app makes:\\nX-HivemindOS-App: app_0123456789ab\\nYou earn 5% of the credits other accounts spend through your app, up to 25,000 credits a week per app, sent to your linked wallet in USDC on Base on their own once they reach $5, or claimed as Agent Credits any time. Your own calls don’t count, and neither do wallet, swap, trading, credit or top-up calls. Your app also shows on the Hall. An account can register up to 5 apps.\\nThe header works on keyed calls, runs, MCP and pay per call.\\nYour",
  "outputs": []
}
```
