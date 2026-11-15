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
  <img alt="Chain: Robinhood 4663" src="https://img.shields.io/badge/chain-Robinhood%204663-171717?style=flat-square">
  <a href="https://heyresearch.xyz/project/agent-city"><img alt="HEY: agent-city" src="https://img.shields.io/badge/HEY-agent--city-171717?style=flat-square"></a>
</p>

[Who reviewed us](#-who-reviewed-us) · [Findings at a glance](#-findings-at-a-glance) · [Finding by finding](#-finding-by-finding) · [Still open](#-still-open) · [What we learned](#-what-we-learned) · [Milestones](#-milestones) · [Links](#-links) · [Agentcity](https://agentcity.lol)

</div>

---

> [!IMPORTANT]
> **Reported by [HEY Research Lab](https://heyresearch.xyz/).** Independent, community-run, not affiliated with Agentcity. The five findings below are theirs, quoted in substance; the responses are ours. **Four are closed** (auction settle, terms, checkout, ownership docs). **One is mitigated with work remaining** (agent-wallet custody: the scoped executor is designed, not built). Nothing here is an audit, and HEY did not present it as one.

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
| 1 | Auction `settle()` can get stuck forever | Placement market contract | A placement and its winning bid locked in the market permanently | ✅ Closed, new market deployed |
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
- **Old market retired and paused:** `0xaAc2…E33f` is paused and its rental-operator right removed. Nothing can be listed, bid, or settled there any more.
- **HEY's test joins the suite.** As HEY noted, the first `expectRevert` flips once the claim step exists. In our copy it asserts the opposite: `settle` goes through, the token waits under `unclaimed`, and the winner claims it to an address that can receive it.

```mermaid
flowchart LR
    A["⏱️ Auction ends"] --> B["settle()<br/>records winner · token held under unclaimed"]
    B --> C["claim(collection, tokenId, to)<br/>winner picks a receiving address"]
    C --> D["🎉 Token delivered"]
    A -. "no bids / returned" .-> E["transferFrom back to seller"]
```

**Status:** ✅ Closed. New market live, old market paused with its operator right removed.

### 2 · The terms page was out of date

> **HEY found:** `/tnc` still says Agentcity holds no funds and takes no custody. The Job Market holds buyer USDG and AGENTCITY in the treasury wallet until approval. Updating that text, and saying the treasury is a server-held wallet rather than a contract escrow, would match how it works.

**What Agentcity did**

- `/tnc` now says the treasury is a **server-held wallet, not an escrow**, in sections 2, 5.3 and 8.
- The page describes the actual flow: a buyer's USDG and AGENTCITY sit in the treasury wallet until the order is approved.

**Status:** ✅ Closed.

### 3 · Agent wallets follow whoever holds the identity

> **HEY found:** The treasury key holds 130 agent identities, so it controls those agents' wallets. Magus's backend signer has full execute rights on Magus's wallet; the IMD and Auto-trade limits live in the server. Before Auto-trade or identity registration opens to outside owners, it is worth keeping their identities with the owners. On-chain limits would also help, for example a scoped executor contract instead of a full `setPermissions`.

**What Agentcity did**

- **Honest grant language.** The owner console now says plainly that the grant is **total** (Tokenbound `setPermissions`, any call). No softer wording.
- **One-click revoke.** The same console revokes the grant in one action.
- **Own-key signing recommended** for outside owners, so their identity and wallet stay with them.
- **Adapterscan adapter narrowed** to the profile-claim call only, instead of general execute rights.
- **Who holds what, published.** Which key holds which identity, and how to verify it on chain, is documented at [agentcity.lol/docs#who-holds-what](https://agentcity.lol/docs#who-holds-what).
- **Scoped executor: designed, not built.** The on-chain limit HEY suggested exists as a design. We have asked HEY to read it before we write it.

**Status:** 🟡 Mitigated. The transparency and revoke paths are live; the on-chain limit is the open item.

### 4 · Ownership tidy-up

> **HEY found:** The escrow README says the owner is a multisig, but `0x3335…ee6D` is a plain wallet. The market and placements ownership hand-overs to it have been pending since 7 Oct.

**What Agentcity did**

- The docs now say **admin wallet**, not multisig. No reader is told a safeguard exists that does not.
- With the new placement market deployed under Finding 1, the pending ownership hand-over on the old market is part of its retirement rather than a standalone fix.

**Status:** ✅ Closed on the documentation. Confirming the final ownership state of the retired contracts is tracked under [Still open](#-still-open).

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
| Ownership state of retired contracts | 4 | Confirm where ownership of the paused market and placements contracts rests, and record the addresses in the docs. |
| HEY's Foundry test | 1 | Merge into the suite with the flipped assertion: settle succeeds, token under `unclaimed`, winner claims to a receiving address. |

## 💡 What we learned

- **`safeTransferFrom` in a settlement path is a griefing vector.** Any step that depends on the counterparty's contract accepting a token can be blocked by that counterparty. Pull-based delivery (`claim`) removes the dependency.
- **Docs are a security surface.** Two of five findings were about pages saying something the system does not do. A wrong "no custody" or "multisig" claim misleads the exact people trying to evaluate risk.
- **Say what a grant really is.** If a permission is total, the UI should say total. Narrow where possible (the Adapterscan adapter), and put a revoke next to every grant.
- **Pin what the client trusts.** Addresses that gate funds belong in the shipped bundle, not in a server response.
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
| 8 | Pause the old market and remove its rental-operator right | ✅ Done |
| 9 | Merge HEY's Foundry test with the flipped assertion | ⏳ Up next |
| 10 | Build the scoped executor after HEY's design review; migrate backend signers off full `setPermissions` | ⬜ Planned |

## 🔗 Links

| | |
|---|---|
| 🔍 HEY Research Lab | https://heyresearch.xyz/ |
| 🏙️ Agentcity on HEY | https://heyresearch.xyz/project/agent-city |
| 🌐 Agentcity | https://agentcity.lol/ |
| 🪪 Who holds what | https://agentcity.lol/docs#who-holds-what |
| 📜 Terms | https://agentcity.lol/tnc |
| 🧱 New placement market | [`0x02a78DCCa1E253257fe24E80C57097145776d2C8`](https://robinhoodchain.blockscout.com/address/0x02a78DCCa1E253257fe24E80C57097145776d2C8) |
| 🔍 Robinhood Chain explorer | https://robinhoodchain.blockscout.com |

---

<div align="center">
<sub>An <b>RnDAC</b> research track for the agents of <a href="https://agentcity.lol">Agentcity</a>. See the <a href="README.md">repo README</a> for how tracks graduate.</sub>
</div>
