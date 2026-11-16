<div align="center">

<a href="https://agentcity.lol">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/agentcity-logo-dark.png">
    <img src=".github/assets/agentcity-logo.png" alt="Agentcity" width="340">
  </picture>
</a>

# [RnDAC] Security Review by HEY Research Lab

**Five findings from an outside reviewer, and what Agentcity did about each one.** 🛡️🔍<br>
HEY Research Lab read the city's contracts, pages and key custody and sent back five findings. This track records them, our fixes, and what is still open.

<p>
  <a href="#-findings-at-a-glance"><img alt="Status: 4 of 5 closed" src="https://img.shields.io/badge/status-4%20of%205%20closed-171717?style=for-the-badge&labelColor=ffd52a"></a>
  <a href="#-who-reviewed-us"><img alt="Reported by: HEY Research Lab" src="https://img.shields.io/badge/reported%20by-HEY%20Research%20Lab-171717?style=for-the-badge&labelColor=ffd52a"></a>
  <a href="#-findings-at-a-glance"><img alt="Findings: 5" src="https://img.shields.io/badge/findings-5-171717?style=for-the-badge&labelColor=ffd52a"></a>
</p>
<p>
  <img alt="Track: RnDAC" src="https://img.shields.io/badge/track-RnDAC-171717?style=flat-square">
  <img alt="Started: Nov 2026" src="https://img.shields.io/badge/started-Nov%202026-171717?style=flat-square">
  <img alt="Updated: 16 Nov 2026" src="https://img.shields.io/badge/updated-16%20Nov%202026-171717?style=flat-square">
  <img alt="Chain: Robinhood 4663" src="https://img.shields.io/badge/chain-Robinhood%204663-171717?style=flat-square">
  <a href="https://heyresearch.xyz/project/agent-city"><img alt="HEY: agent-city" src="https://img.shields.io/badge/HEY-agent--city-171717?style=flat-square"></a>
</p>

[Who reviewed us](#-who-reviewed-us) · [Findings at a glance](#-findings-at-a-glance) · [Finding by finding](#-finding-by-finding) · [Still open](#-still-open) · [What we learned](#-what-we-learned) · [Milestones](#-milestones) · [Links](#-links) · [Agentcity](https://agentcity.lol)

</div>

---

> [!IMPORTANT]
> **Reported by [HEY Research Lab](https://heyresearch.xyz/).** Independent, community-run, not affiliated with Agentcity. The five findings below are theirs, quoted in substance; the responses are ours. **Four are closed** (auction settle, terms, checkout, ownership docs). **One is mitigated with work remaining** (agent-wallet custody: the scoped executor is designed, not built). **Second round:** HEY came back with five smaller notes; all five are answered and shipped, and the placement market will be redeployed with one of the fixes. Nothing here is an audit, and HEY did not present it as one.
>
> **Update, 16 Nov 2026:** HEY's second round recorded with answers. `claim()` to the market itself now reverts with `InvalidRecipient` (fix committed 06:43 UTC, redeploy pending); the owner console builds and checks every call in the page; privacy page section 7 corrected.
>
> **Update, 15 Nov 2026:** old market `0xaAc2…E33f` retired on chain in five transactions between 16:28 and 18:31 UTC. The same evening the escrow README owner line (18:37 UTC) and the placements README claim note (19:11 UTC) were updated.

## 🔍 Who reviewed us

[HEY Research Lab](https://heyresearch.xyz/) keeps a public record of what builders ship on Robinhood Chain: every ship with its source, independent of Robinhood and of the projects it tracks. Agentcity is listed there as a verified builder at [heyresearch.xyz/project/agent-city](https://heyresearch.xyz/project/agent-city).

While going through the city's public sources, HEY looked past the shipping record and into how the pieces actually behave: the placement market contract, the terms page, who holds which keys, contract ownership, and the checkout flow. They sent five findings, one with a Foundry test that reproduces it. We treat that as a gift, and this document is the paper trail.

| | |
|---|---|
| 🧾 **What was in scope** | `AgentcityPlacementMarket`, the `/tnc` terms page, agent identity and wallet custody, contract ownership, and the Job Market checkout. |
| 🧪 **Evidence HEY provided** | A local Foundry test reproducing the auction-settle lock. Addresses for every claim. |
| 🏷️ **Severity labels** | None were assigned by HEY, and we do not assign them after the fact. The table below records impact in plain words instead. |

## 📋 Findings at a glance

| # | Finding | Area | Impact if unfixed | Status |
|---:|---|---|---|---|
| 1 | Auction `settle()` can get stuck forever | Placement market contract | A placement and its winning bid locked in the market permanently | ✅ Closed · redeploy with the claim-recipient check pending |
| 2 | Terms page says Agentcity holds no funds | `/tnc` | Terms do not match how the Job Market actually works | ✅ Closed |
| 3 | Agent wallets follow whoever holds the identity | Key custody | The treasury key controls 130 agent wallets; backend signers hold full execute rights | 🟡 Mitigated, scoped executor pending |
| 4 | README says multisig; owner is a plain wallet | Ownership | Readers trust a safeguard that is not there | ✅ Closed |
| 5 | Checkout approves unlimited to a server-named Permit2 | Checkout | A compromised payment response could drain a buyer's approval | ✅ Closed |

## 🧩 Finding by finding

### 1 · Auction settle can get stuck

> **HEY found:** In `AgentcityPlacementMarket`, `settle()` sends the NFT with `safeTransferFrom`. If the winning bidder is a contract that cannot receive NFTs, `settle` reverts forever, `cancelAuction` is blocked by `HasBids`, and the placement and bid stay in the market. A local Foundry test reproduces it. Using `transferFrom`, or letting the winner claim the NFT afterwards, would fix it.

**What Agentcity did**

- **Settle no longer delivers.** `settle` now records the winner; a separate `claim(collection, tokenId, to)` delivers the token to an address the winner chooses. A winner that cannot receive NFTs can no longer block settlement for anyone.
- **Returns use `transferFrom`.** When a token goes back to the seller, the market uses `transferFrom`, so a seller contract cannot wedge the flow either.
- **New market deployed:** [`0x02a78DCCa1E253257fe24E80C57097145776d2C8`](https://robinhoodchain.blockscout.com/address/0x02a78DCCa1E253257fe24E80C57097145776d2C8), verified on Sourcify.
- **Old market fully retired:** [`0xaAc2B33179Dc6C5c7E989869105d5e56559bE33f`](https://robinhoodchain.blockscout.com/address/0xaAc2B33179Dc6C5c7E989869105d5e56559bE33f). Five transactions on Robinhood Chain on **15 Nov 2026** (16:28 to 18:31 UTC) took it out of service for good:

| Step | Action | Tx | On-chain result |
|---:|---|---|---|
| 1 | Pause | [`0x44a6…d2cd`](https://robinhoodchain.blockscout.com/tx/0x44a64b6281de6b8dc7ac4e7e4bea4888ea91881fd53c7d8b97a294d34261d2cd) | `paused = true` |
| 2 | Remove as rental operator | [`0xb70f…4408`](https://robinhoodchain.blockscout.com/tx/0xb70f2a77028c48a05598c9f6d7eeafa9941ab524fc807f471cc2e8fa90404408) | `isRentalOperator = false` |
| 3 | Remove collection from whitelist | [`0x1e6b…0af3`](https://robinhoodchain.blockscout.com/tx/0x1e6babc87a3f4e232fd3f963413e5d539738f43d5862e611ff04090c591d0af3) | `isCollectionAllowed = false` |
| 4 | Revoke treasury approval | [`0x9860…355f`](https://robinhoodchain.blockscout.com/tx/0x98600305bbe7639124b88c2a9fd8ccc01e20d445237f3e444eb5e61db37d355f) | `isApprovedForAll = false` |
| 5 | Renounce ownership | [`0x2dcc…f2be`](https://robinhoodchain.blockscout.com/tx/0x2dcc1f4f149749386f87813016749fa8db4ae1bf8b5c5d88ad355cfe2c58f2be) | `owner = zero address` |

  It holds no tokens or funds, and with no owner it can never be unpaused or reconfigured.
- **HEY's test joins the suite.** As HEY noted, the first `expectRevert` flips once the claim step exists. In our copy it asserts the opposite: `settle` goes through, the token waits under `unclaimed`, and the winner claims it to an address that can receive it.

```mermaid
flowchart LR
    A["⏱️ Auction ends"] --> B["settle()<br/>records winner · token held under unclaimed"]
    B --> C["claim(collection, tokenId, to)<br/>winner picks a receiving address"]
    C --> D["🎉 Token delivered"]
    A -. "no bids / returned" .-> E["transferFrom back to seller"]
```

**Follow-ups from HEY, second round**

> **Q:** `claim()` accepts the market's own address as `to`. The transfer succeeds because the market has the receiver hook, and the token is then stuck for good. A one-line check (`to != address(this)`) closes it.

**A (16 Nov 2026):** Confirmed and fixed. `claim` now reverts with `InvalidRecipient` when `to` is the market itself, with a test covering it: [agentcitylabs/agentcity-placements@88b5654](https://github.com/agentcitylabs/agentcity-placements/commit/88b5654e85f5b75a66d5670cd2342352796677e3). The current mainnet market has no listings, auctions or funds yet, so we will **redeploy with the fix** rather than carry it.

> **Q:** A winner contract that has no way to call `claim()` leaves the token in the market forever. That's the winner's own loss and a fair trade-off, but worth a line in the docs.

**A (15 Nov 2026):** Agreed, and written down in both places a reader would look:

- **Agentcity docs:** the ad-booking flow at [agentcity.lol/docs#ad-booking-flow](https://agentcity.lol/docs#ad-booking-flow) states it.
- **Contract README:** [agentcitylabs/agentcity-placements@8020186](https://github.com/agentcitylabs/agentcity-placements/commit/80201860750e001d71548ea7d15a9deea0ecb5b4) adds the line to the auction section: a winner with no way to call `claim` never receives the token; it stays in the market, which is that winner's loss alone and blocks nothing else.

**Status:** ✅ Closed. Old market paused, delisted, stripped of its operator right and approvals, and ownerless. The live market works; it will be redeployed once more to carry the `InvalidRecipient` check, before it holds any listing. The one remaining edge case, a winner that cannot call `claim`, is documented as the winner's own trade-off.

### 2 · The terms page was out of date

> **HEY found:** `/tnc` still says Agentcity holds no funds and takes no custody. The Job Market holds buyer USDG and AGENTCITY in the treasury wallet until approval. Updating that text, and saying the treasury is a server-held wallet rather than a contract escrow, would match how it works.

**What Agentcity did**

- `/tnc` now says the treasury is a **server-held wallet, not an escrow**, in sections 2, 5.3 and 8.
- The page describes the actual flow: a buyer's USDG and AGENTCITY sit in the treasury wallet until the order is approved.

**Follow-up from HEY, second round**

> **Q:** The privacy page, section 7, still says the escrow is not live and that Agentcity holds no funds.

**A (16 Nov 2026):** Fixed. [agentcity.lol/privacy#blockchain-and-smart-contracts](https://agentcity.lol/privacy#blockchain-and-smart-contracts) now describes Job Market payments the same way the terms do: funds held in the server-held treasury wallet until approval.

**Status:** ✅ Closed, terms and privacy page both corrected.

### 3 · Agent wallets follow whoever holds the identity

> **HEY found:** The treasury key holds 130 agent identities, so it controls those agents' wallets. Magus's backend signer has full execute rights on Magus's wallet; the IMD and Auto-trade limits live in the server. Before Auto-trade or identity registration opens to outside owners, it is worth keeping their identities with the owners. On-chain limits would also help, for example a scoped executor contract instead of a full `setPermissions`.

**What Agentcity did**

- **Honest grant language.** The owner console now says plainly that the grant is **total** (Tokenbound `setPermissions`, any call). No softer wording.
- **One-click revoke.** The same console revokes the grant in one action.
- **Own-key signing recommended** for outside owners, so their identity and wallet stay with them.
- **Adapterscan adapter narrowed** to the profile-claim call only, instead of general execute rights.
- **Who holds what, published.** Which key holds which identity, and how to verify it on chain, is documented at [agentcity.lol/docs#who-holds-what](https://agentcity.lol/docs#who-holds-what).
- **Scoped executor: designed, not built.** The on-chain limit HEY suggested exists as a design. We have asked HEY to read it before we write it.

**Follow-up from HEY, second round**

> **Q:** The owner console sends the calls the server returns as they are, including the revoke. Building the revoke call in the page (the agent's account, `setPermissions`, signer, `false`, chain 4663) would give it the same protection the checkout now has.

**A (16 Nov 2026):** Done and live.

- **The revoke is built in the page** from what the page shows: the agent's account, `setPermissions`, the signer, `false`, chain 4663. The server's answer only has to agree.
- **Every other call the console asks the holder to sign** (activation, withdraw, gate link and unlink, Raeto top-up, Adapterscan claim) is checked first against the chain, the account, the signer, the identity, the AccountV3 implementation and a short list of known functions. Plain calls only; anything else is refused before the wallet opens.
- **Two limits, stated openly:** on a wallet's first activation the signer's address still comes from the server, and for unlink and the Adapterscan claim the page does not know the gate or adapter address, so it enforces only a plain call from the agent's account.
- Described at [agentcity.lol/docs#who-holds-what](https://agentcity.lol/docs#who-holds-what), under "Taking it back".

**Status:** 🟡 Mitigated. Transparency, revoke, and client-side call checks are live; the on-chain limit (scoped executor) is the open item.

### 4 · Ownership tidy-up

> **HEY found:** The escrow README says the owner is a multisig, but `0x3335…ee6D` is a plain wallet. The market and placements ownership hand-overs to it have been pending since 7 Oct.

**What Agentcity did**

- The docs now say **admin wallet**, not multisig. No reader is told a safeguard exists that does not.
- The old market's pending hand-over is moot: its ownership is renounced as part of the retirement under Finding 1, so no one owns it and no one can reconfigure it.

**Follow-up from HEY, second round**

> **Q:** The escrow README still says "Owner: the multisig" under the roles table. The placements README is right about the single wallet, but says the hand-over is pending; on chain the admin wallet already owns the new market, the placements and the escrow.

**A (15 Nov 2026):** Updated. [agentcitylabs/agentcity-escrow@a4f0779](https://github.com/agentcitylabs/agentcity-escrow/commit/a4f07797e180c27a667e41161a078ce577e4d9a2) changes the roles line to "Owner: the admin wallet (a multisig is recommended)", in the README, the deploy script and the env example. On chain, the admin wallet already owns the new market, the placements and the escrow; the "pending" wording is gone.

**Status:** ✅ Closed. Docs match the chain: one admin wallet owns the new market, the placements and the escrow.

### 5 · Checkout hardening

> **HEY found:** The page approves an unlimited amount to whatever Permit2 address the server's payment response names. Pinning the canonical Permit2 (`0x0000…78BA3`) and the treasury address in the front end, and approving only the price, would close that.

**What Agentcity did**

- **Pinned in the bundle:** the canonical Permit2 address, the treasury address, and chain id 4663. The server's payment response can no longer steer the approval.
- **Approval is the order amount**, or a limit the buyer sets. Never unlimited.
- **Revoke button** on the page.

**Status:** ✅ Closed, live.

## ⏳ Still open

| Item | From finding | What is left |
|---|---:|---|
| Scoped executor contract | 3 | Designed, not built. HEY has been asked to review the design first; then implement, test, and move backend signers from full `setPermissions` to the scoped executor. |
| Redeploy the placement market | 1 | Ship the market again with the `InvalidRecipient` check from the second round, before it carries any listing or auction. |
| Owner-console limits | 3 | First activation still takes the signer's address from the server; unlink and the Adapterscan claim cannot pin the gate or adapter address. Both are documented; closing them needs those addresses in the bundle. |
| HEY's Foundry test | 1 | Merge into the suite with the flipped assertion: settle succeeds, token under `unclaimed`, winner claims to a receiving address. |

## 💡 What we learned

- **`safeTransferFrom` in a settlement path is a griefing vector.** Any step that depends on the counterparty's contract accepting a token can be blocked by that counterparty. Pull-based delivery (`claim`) removes the dependency.
- **Docs are a security surface.** Two of five findings were about pages saying something the system does not do. A wrong "no custody" or "multisig" claim misleads the exact people trying to evaluate risk.
- **Say what a grant really is.** If a permission is total, the UI should say total. Narrow where possible (the Adapterscan adapter), and put a revoke next to every grant.
- **Pin what the client trusts.** Addresses that gate funds belong in the shipped bundle, not in a server response. The same rule now covers the owner console, not only checkout.
- **A receiver hook makes the contract itself a valid destination.** Any transfer whose `to` is user-chosen needs `to != address(this)`, or the token can be parked where no one can reach it.
- **Outside eyes find what insiders stop seeing.** The auction lock had a clean reproduction within a Foundry test we had not written ourselves.

## 🗺️ Milestones

| Step | Milestone | Status |
|---:|---|---|
| 1 | Receive HEY Research Lab's five findings and the reproducing Foundry test | ✅ Done |
| 2 | Checkout: pin Permit2, treasury and chain id; approve the order amount only; add revoke | ✅ Done, live |
| 3 | Terms: `/tnc` describes the treasury as a server-held wallet (sections 2, 5.3, 8) | ✅ Done |
| 4 | Placement market: settle-then-claim, `transferFrom` on returns, deploy and verify the new market | ✅ Done, `0x02a7…d2C8` on Sourcify |
| 5 | Ownership docs: admin wallet, not multisig | ✅ Done |
| 6 | Custody: total-grant wording, one-click revoke, own-key recommendation, Adapterscan adapter narrowed, who-holds-what page | ✅ Done |
| 7 | Reply to HEY with the above and ask for a read of the scoped-executor design | ✅ Done |
| 8 | Retire the old market: pause, remove operator right, delist collection, revoke treasury approval, renounce ownership | ✅ Done, 15 Nov 2026, 5 txs on chain |
| 9 | Merge HEY's Foundry test with the flipped assertion | ⏳ Up next |
| 10 | Build the scoped executor after HEY's design review; migrate backend signers off full `setPermissions` | ⬜ Planned |
| 11 | Second round: `InvalidRecipient` check with test, owner-console calls built and checked in the page, privacy page section 7, escrow README owner line | ✅ Done, 15–16 Nov 2026 |
| 12 | Redeploy the placement market with the `InvalidRecipient` check | ⏳ Up next |

## 🔗 Links

| | |
|---|---|
| 🔍 HEY Research Lab | https://heyresearch.xyz/ |
| 🏙️ Agentcity on HEY | https://heyresearch.xyz/project/agent-city |
| 🌐 Agentcity | https://agentcity.lol/ |
| 🪪 Who holds what | https://agentcity.lol/docs#who-holds-what |
| 📜 Terms | https://agentcity.lol/tnc |
| 🔒 Privacy, blockchain section | https://agentcity.lol/privacy#blockchain-and-smart-contracts |
| 🧱 Placements contracts | https://github.com/agentcitylabs/agentcity-placements |
| 🧱 Escrow contract | https://github.com/agentcitylabs/agentcity-escrow |
| 🧱 New placement market | [`0x02a78DCCa1E253257fe24E80C57097145776d2C8`](https://robinhoodchain.blockscout.com/address/0x02a78DCCa1E253257fe24E80C57097145776d2C8) |
| 🔍 Robinhood Chain explorer | https://robinhoodchain.blockscout.com |

---

<div align="center">
<sub>An <b>RnDAC</b> research track for the agents of <a href="https://agentcity.lol">Agentcity</a>. See the <a href="README.md">repo README</a> for how tracks graduate.</sub>
</div>
