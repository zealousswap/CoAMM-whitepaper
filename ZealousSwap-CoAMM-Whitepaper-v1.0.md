# Zealous Swap CoAMM

### A Constant-Product Automated Market Maker on Kaspa L1 Covenants

**Zealous Swap on Kaspa L1, introducing the Covenant AMM (CoAMM): a constant-product exchange that lives entirely in native covenants, with no virtual machine, no layer two, and no bridge.**

| | |
|---|---|
| **Authors** | Louis Saad, Ramy Lahoud |
| **Affiliation** | Zealous Labs |
| **Version** | 1.0 |
| **Date** | July 2026 |
| **Status** | Public specification draft |
| **Network** | Kaspa testnet-10 (Toccata covenants) |
| **Contract License** | BUSL-1.1; commercial, production, or competing use requires written permission from Louis Saad |
| **Website** | [zealousswap.com](https://www.zealousswap.com) |

> **Originating work.** The Covenant AMM (CoAMM) architecture described here, its two-family pool/asset design, the exact 128-bit constant-product check over Kaspa's 64-bit script, the covenant-owned reserve pattern, and the single-transaction multi-hop route are original engineering by Zealous Labs, presented to the public for the first time in this paper. Kaspa gained covenants with the Toccata upgrade. To our knowledge, Zealous Swap is the first constant-product AMM that runs natively in Kaspa L1 covenants, and the first to settle a token-to-token trade across two independent covenant pools in a single atomic transaction.

---

## Abstract

The constant-product automated market maker is the dominant primitive for on-chain spot liquidity. Every widely deployed version of it runs inside a general-purpose smart-contract virtual machine on an account-model chain, where a pool is a mutable contract account and a swap is a call that mutates its storage. Kaspa is a proof-of-work BlockDAG with a UTXO ledger and no such virtual machine. Its Toccata upgrade added covenants: spending conditions that can inspect the transaction spending them, so a coin can constrain how it is allowed to move.

This paper specifies a constant-product AMM built entirely from those covenants. A pool is a covenant UTXO whose native KAS balance is one reserve and whose paired asset is a second covenant note owned by the pool's own consensus-assigned identity. A swap is a single transaction that spends the pool and reproduces it with updated reserves, with the constant-product invariant checked in-script. Liquidity provision, withdrawal, and fee collection follow the same pattern. Because the paired asset is itself a covenant token in a separate family, the pool enforces trade economics by observing that token's transition inside the same transaction, a form of inter-covenant communication.

Two properties fall out of the design that are hard to obtain on account-model chains. First, every operation is atomic by construction: the covenant either permits the exact exchange or the transaction does not exist, with no partially-applied state and no custody window. Second, a token-to-token trade routes through two pools in one transaction, where the intermediate KAS never exists as a UTXO because the transaction's own value conservation carries it between the two legs.

The paper covers the covenant model, the transaction anatomy of every operation, the exact arithmetic that makes constant-product pricing safe on a 64-bit stack machine, the fee architecture, the UTXO note management that lets a user trade any amount, the multi-hop route, and the security and economic properties of the whole system.

> Zealous Swap already operates as the largest DEX on the Igra and Kasplex layer-two ecosystems. The CoAMM is the same protocol family brought down to Kaspa's base layer now that covenants make it possible. The two share a brand, a team, and one goal: the liquidity layer of Kaspa.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Background: Kaspa Covenants and AMMs on UTXO Chains](#2-background-kaspa-covenants-and-amms-on-utxo-chains)
3. [The Covenant AMM Primitive](#3-the-covenant-amm-primitive)
4. [System Architecture](#4-system-architecture)
5. [Covenant Transaction Anatomy](#5-covenant-transaction-anatomy)
6. [Exact Constant-Product Math in 64-Bit Script](#6-exact-constant-product-math-in-64-bit-script)
7. [Swaps](#7-swaps)
8. [Liquidity Provision and Withdrawal](#8-liquidity-provision-and-withdrawal)
9. [Note Management: Split, Join, and Change-Making](#9-note-management-split-join-and-change-making)
10. [Multi-Hop Atomic Routing](#10-multi-hop-atomic-routing)
11. [Fee Architecture](#11-fee-architecture)
12. [The Paired Asset: A Covenant Token](#12-the-paired-asset-a-covenant-token)
13. [Security Model](#13-security-model)
14. [Kaspa L1 Execution Properties](#14-kaspa-l1-execution-properties)
15. [Comparative Analysis](#15-comparative-analysis)
16. [Bootstrap and Launch](#16-bootstrap-and-launch)
17. [Limitations and Future Work](#17-limitations-and-future-work)
18. [Appendix A: Notation and Glossary](#appendix-a-notation-and-glossary)
19. [Appendix B: Reference Constants](#appendix-b-reference-constants)

---

## 1. Introduction

### 1.1 Background

Zealous Swap is a constant-product DEX. It runs today on Igra and Kasplex, the two layer-two ecosystems built around Kaspa, where it is the largest exchange by liquidity. Both of those deployments use an account-model execution environment, where a pool is a contract account and a swap is a function call.

Kaspa's base layer is different. Kaspa is a proof-of-work BlockDAG that orders blocks with GHOSTDAG and, after the Crescendo upgrade, produces ten blocks per second at roughly hundred-millisecond block times. Its ledger is UTXO-based, like Bitcoin, and until recently its script had no way to constrain how a coin was spent beyond checking signatures. The Toccata upgrade changed that. It added covenants: a set of introspection operations (specified across KIP-16, KIP-17, KIP-20, and KIP-21) that let a spending script read the transaction spending it, including the values, scripts, and consensus-assigned identities of the transaction's own inputs and outputs.

Covenants make stateful applications possible on Kaspa L1 without a virtual machine in the account-model sense. There is a script engine, a stack machine descended from Bitcoin Script, but there is no general-purpose execution layer, no global mutable contract storage, and no Turing-complete computation. Application state lives in UTXOs and moves forward under covenant validation. This paper describes how a full constant-product AMM is built inside that model.

### 1.2 What the CoAMM Is

The Covenant AMM (CoAMM) is a constant-product exchange in which the pool is a covenant UTXO. One reserve is the pool UTXO's own native KAS value. The other reserve is a covenant token note held under the pool's consensus-assigned covenant identity. Each interaction with the pool is a single Kaspa transaction that consumes the pool UTXO and re-creates it with updated reserves, subject to an in-script check of the constant-product invariant.

The CoAMM supports the operations a constant-product AMM is expected to support:

1. Swap native KAS for the paired token, and the reverse.
2. Provide liquidity by depositing both sides, receiving liquidity-share notes.
3. Withdraw liquidity by burning share notes for a pro-rata claim on both reserves.
4. Collect the protocol's share of accrued fees.
5. Trade one token for another by routing through two pools in a single atomic transaction.

Everything is non-custodial and enforced by consensus. No operator, and no code outside the covenant, can move a user's funds or a pool's reserves except through a transaction the covenant validates.

### 1.3 What the CoAMM Is Not

- Not a virtual-machine contract. There is no EVM, no WASM runtime, and no general-purpose execution layer. The pool is a script covenant, and the invariant is enforced by Kaspa script opcodes.
- Not custodial or upgradeable. A deployed pool has a fixed template. There is no admin key that can move reserves or user notes, and the only privileged action is the fee-wallet claim of already-accrued protocol fees.
- Not a concentrated-liquidity or curve-family variant. Version 1.0 is a constant-product ($x \cdot y = k$) pool with a flat fee, chosen for a small, auditable covenant.
- Not a replacement for the layer-two Zealous Swap deployments. The base-layer CoAMM and the layer-two AMMs serve different users and coexist.

### 1.4 Contributions

The contributions this paper claims are engineering results, not incremental parameter changes:

1. **A constant-product AMM native to Kaspa L1 covenants.** A pool is a covenant UTXO. A swap is one transaction that reproduces the pool with updated reserves under an in-script invariant check. No virtual machine is involved.
2. **The covenant-owned reserve.** The paired token reserve is a covenant token note owned by the pool's own covenant identity, so the token can be moved only by a transaction that spends the pool. The pool controls its reserve without holding a private key.
3. **Inter-covenant enforcement of trade economics.** The pool and the token are separate covenant families. The pool observes the token's transition inside the same transaction and pins the successor token states, so both families validate the same trade independently.
4. **Exact constant-product pricing on a 64-bit stack machine.** Kaspa script integers are 64-bit and reserve products overflow them. The invariant is checked exactly in 128 bits using three-limb integer arithmetic, with all operands bounded so every intermediate stays within signed 64-bit range. No fixed-point loss, no external proof system.
5. **Single-transaction multi-hop routing.** A token-to-token trade spends two pools and two token families in one transaction. The intermediate KAS is never a UTXO; the transaction's value conservation carries it between the two legs. Each covenant validates only its own part of the trade.

We publish this specification so the design can be studied, evaluated, and integrated. Zealous Swap is the first deployment of a CoAMM. We intend it to be the first of many.

---

## 2. Background: Kaspa Covenants and AMMs on UTXO Chains

### 2.1 Why AMMs Are Hard on a UTXO Chain

A constant-product AMM needs three things: persistent pool state (the two reserves), a rule that constrains how that state may change (the invariant), and permissionless access (anyone may swap). On an account-model chain all three are easy. The pool is a contract account, its reserves are storage slots, the invariant is a line of code in the swap function, and access is a public method.

A UTXO chain has none of that natively. There are no accounts and no persistent mutable storage; there are only coins that get created and destroyed. A "pool" can only be a UTXO, and a UTXO is immutable: you do not change it, you spend it and create new ones. Before covenants, a UTXO's spending script could check a signature but could not say anything about the outputs of the transaction spending it. So there was no way to force a spender to re-create the pool with correctly-updated reserves. Anyone who could satisfy the spending condition could take the whole UTXO and pay out however they liked.

Covenants remove that limitation. A covenant script can read the transaction that is spending it and require that specific outputs exist with specific values and scripts. That is exactly the missing ability. A pool covenant can now say: you may spend me only if you create an output that pays the same pool code, carries the correct new reserves, and satisfies the constant-product invariant.

### 2.2 The Toccata Covenant Toolbox

The CoAMM uses the following covenant capabilities, all introduced by Toccata:

- **Transaction introspection.** A script can read the values and script public keys of the transaction's inputs and outputs, and the transaction's structure. This lets a covenant require that an output carries an exact value or an exact script.
- **Covenant identities.** Every covenant UTXO carries a consensus-assigned covenant id that persists across its spend chain. A script can read the covenant id of any input or output. This gives a pool a stable identity that survives every swap, and lets one covenant require that another specific covenant participates in the same transaction.
- **Authorized-output introspection.** A script can enumerate the outputs authorized by a given input and read their indices. This is the mechanism a leader input uses to constrain its own successors.
- **Covenant input and output enumeration by id.** A script can count and index the inputs and outputs that belong to a given covenant id. This is the mechanism one covenant uses to observe another covenant's transition in the same transaction.

Kaspa spends covenants through pay-to-script-hash. A UTXO commits to a script hash; spending it reveals the full script, which the engine then runs against the transaction. The commitment is a template hash over the parts of the script that are fixed, with the mutable state living in a region that is excluded from the hash. Two pool UTXOs with the same code but different reserves therefore share one template and one template hash, and differ only in the state region. Section 4 makes this precise.

### 2.3 The Design Consequence

Because a pool is a UTXO and a swap spends it, only one spend of a given pool UTXO can be confirmed. Concurrent swappers reference the same pool UTXO and conflict; consensus confirms one, and the others become invalid and must be rebuilt against the new state. This serial-per-pool behavior is inherent to any UTXO AMM. Section 13 discusses how Kaspa's ten-blocks-per-second cadence keeps the rebuild-and-retry loop cheap, and Section 17 discusses batching as future work.

---

## 3. The Covenant AMM Primitive

This section defines the CoAMM at the level of its rules, independent of any particular contract language. Section 4 onward describes the deployed implementation.

### 3.1 Definition

A **Covenant AMM** is a constant-product market with the following structure:

1. **The pool is a covenant UTXO.** It carries persistent state (liquidity-share supply, fee accounting, and the identity of the paired asset) in the mutable region of its script, and it holds one reserve as its own native KAS value.
2. **The paired reserve is a second covenant note** whose owner is the pool's covenant id. It can be spent only inside a transaction that also spends the pool.
3. **Every interaction is a covenant transition.** A transaction spends the pool UTXO and creates a successor pool UTXO under the same template, with updated state, plus the outputs the interaction requires (a token payout, a liquidity note, a change output). The pool script validates the successor and the reserve movement.
4. **Pricing is the constant-product invariant.** For reserves $(V, T)$ of KAS and token, a swap is valid only if the product of the post-trade reserves is at least the product of the pre-trade reserves, after crediting the fee. The pool checks this in-script.

The invariant is the price function. There is no oracle and no external price input. The reserves are the only state the price depends on.

### 3.2 The Reserve Duality

The two reserves are represented differently, and the difference matters.

The KAS reserve is the pool UTXO's own value. When a swap adds KAS to the pool, the successor pool output simply has a higher value; when a swap removes KAS, it has a lower value. The pool script reads its own input value and constrains its successor output value directly. There is no wrapped-KAS accounting, and the reserve is real native KAS.

The token reserve is a separate covenant note. A pool cannot hold arbitrary tokens "inside" itself the way an account-model contract holds an ERC-20 balance, because a UTXO has one native value and no token map. Instead the pool owns a token note through the token's covenant-id ownership mode: the note records that its owner is the pool's covenant id, and the token covenant releases it only when a witness input carrying that covenant id is present. Since the pool is that covenant, spending the pool authorizes moving the reserve note.

### 3.3 Why Two Covenant Families

The pool and the token are deployed as two separate covenant families, each with its own covenant id. They could not safely be the same family. If the token reserve lived in the pool's own family, the reserve note's covenant-id ownership check would be satisfied by the reserve note itself (it carries the family's id), and the note would be spendable without the pool's authorization. Separating the families closes that path: the reserve note names a foreign covenant id (the pool's), and only the pool can satisfy it.

The pool then enforces trade economics on the token by observing the token covenant's transition in the same transaction. It counts the token covenant's inputs and outputs by id, reads the reserve note's state, and requires that the successor reserve note carries the exact new amount. Both the pool covenant and the token covenant validate the same transaction independently. This is the inter-covenant communication pattern that the whole CoAMM rests on.

---

## 4. System Architecture

### 4.1 The Three Actors

The CoAMM is built from three covenant contracts, deployed as two apps (covenant families).

| Actor | Family | State | Role |
|---|---|---|---|
| `Pool` | pool family | `lp_supply`, `fee_to`, `protocol_fee_kas`, `protocol_fee_tkn`, `token_covid` | The AMM. Leads every swap, add, remove, and collect. |
| `LpToken` | pool family | `owner`, `amount` | Liquidity-share notes, owned by liquidity providers. |
| `Token` | token family | `owner_identifier`, `identifier_type`, `amount`, `extended_state_digest` | The paired asset, a covenant token (Section 12). |

The `Pool` and `LpToken` actors share one covenant family (one covenant id). The `Token` actor is a second family with its own id. The pool stores the token family's id in its `token_covid` field, so the pool knows which foreign covenant to observe on every trade.

### 4.2 Template Hashing and Pool Identity

A covenant UTXO's script public key is a pay-to-script-hash commitment: `OP_BLAKE2B <32-byte template hash> OP_EQUAL`. Spending it reveals the redeem script, which the engine hashes and compares against the committed value before running it.

The template hash is computed over the fixed parts of the script only:

$$\text{templateHash} = \text{blake2b}\big(\,\text{le64}(|\text{prefix}|)\;\|\;\text{prefix}\;\|\;\text{le64}(|\text{suffix}|)\;\|\;\text{suffix}\,\big)$$

The pool's mutable state is serialized between the prefix and the suffix and is excluded from the hash. Two pool UTXOs that run identical code but hold different reserves therefore have the same template hash and differ only in the state bytes. This is what makes a pool a persistent object: each swap produces a successor with the same template hash, so the pool covenant can require its successor to carry that same hash and know it is re-creating itself rather than paying to arbitrary code.

Pool identity across the whole spend chain is the covenant id, assigned by consensus at genesis and preserved through every transition. Wallets, routers, and indexers refer to a pool by its covenant id, and the reserve note refers to its owner by that same id.

### 4.3 State Layouts

The pool's state fields:

- `lp_supply`: total liquidity shares outstanding, including the permanently locked minimum.
- `fee_to`: the protocol fee wallet, as the blake2b hash of its public key.
- `protocol_fee_kas`, `protocol_fee_tkn`: accrued protocol fees not yet claimed, held inside the pool's own value and reserve note respectively (Section 11).
- `token_covid`: the covenant id of the paired token family.

The liquidity-share note carries an owner hash and an amount. The token note carries the four fields of the covenant-token model in Section 12.

### 4.4 Coordination: Leader and Observed Covenants

A CoAMM transaction combines inputs from more than one covenant family and must coordinate them. The implementation uses two coordination mechanisms.

The pool acts as the **leader**. It reads the outputs authorized by its own input and requires an exact count and an exact shape: a successor pool, and any liquidity or payout outputs the operation defines. Successor pool outputs are validated with a same-template check when the successor is another pool, and with a template check against the committed foreign template when the output is a token or liquidity note.

The token family participates as an **observed covenant**. The pool reads the token's transition by covenant id: it counts the token inputs and outputs, indexes them, reads the reserve note's prior state, and requires the successor reserve (and any token payout) to be exactly the states the trade dictates. The token covenant, in turn, validates its own notes' authorization independently. Neither covenant trusts the other's code; each checks the parts of the transaction it is responsible for.

---

## 5. Covenant Transaction Anatomy

Every CoAMM operation is one transaction. This section describes the shared structure; Sections 7 through 10 give the per-operation shapes.

### 5.1 Reveal and Validation

When a covenant UTXO is spent, its input's signature script pushes the arguments the entry expects, followed by the full redeem script. The engine hashes the revealed script, checks it against the committed template hash, and then executes it against the transaction. The script reads its own state from the revealed bytes, reads whatever it needs from the transaction through introspection, and either succeeds or fails. If it fails, the transaction is invalid and never enters the ledger.

Because the redeem script is revealed on every spend, a pool's full bytecode is public the first time it is used. Anyone can disassemble it, and anyone who has the source can recompile it and confirm the template hash matches. Auditability is a property of the model, not an added feature.

### 5.2 The Leader's Successor Checks

The pool, as leader, enforces the output side of a transition. It reads the number of outputs authorized by its input and requires the exact expected count, then reads each authorized output's index and validates it:

- A successor pool of the same family is validated by a same-template output check, which confirms the output pays the pool template with the given new state and reproduces the pool's committed template fields.
- A token or liquidity output is validated by a template check against the committed template hash for that foreign family, with the successor state supplied and verified.

The pool also reads its own input value and constrains the successor pool's output value, which is how the KAS reserve moves.

### 5.3 Observing the Token Transition

For the token side, the pool works by covenant id. It requires an exact count of token inputs and token outputs belonging to `token_covid`, indexes them, and reads the reserve input's state with a template-checked read (so it proves the reserve input really is a token of the expected template, not an arbitrary input in the same group). It then requires each observed token output to become the exact successor state the trade defines. A fresh output, such as a token payout to the trader, is validated against the token's template hash; a continuation of an observed input, such as the reserve note after a split, is validated against the same template the input was read with.

### 5.4 Peer Authorization

Inputs that belong to the user, such as a token note being sold or a liquidity note being burned, are authorized by the note's own covenant. A pubkey-owned token note requires the owner's signature over the transaction. A liquidity note requires the owner's signature to redeem. The pool does not sign these; it only observes their effect on reserves. A note owned by covenant id (the reserve) is authorized by the presence of the pool input carrying that id, which the token covenant checks.

### 5.5 Compute Budget and Storage Mass

Two Kaspa-specific transaction constraints apply.

Every covenant input commits a compute budget in script units. The budget is measured by executing the input's script once and recording the units used, then committing a value that covers it. This bounds the work a validator must do.

Kaspa charges storage mass to discourage creating tiny outputs. The charge is dominated by the reciprocal of each output's value, so an output worth a very small amount of KAS carries a large storage mass. The CoAMM keeps every covenant note funded with a small fixed KAS amount above the storage-mass floor, and it rejects trades whose KAS proceeds would fall below that floor. Section 14 gives the numbers.

---

## 6. Exact Constant-Product Math in 64-Bit Script

### 6.1 The Overflow Problem

Kaspa script integers are signed 64-bit. The constant-product invariant compares products of reserves, and reserves at sompi scale overflow 64 bits quickly. A pool holding a hundred KAS on each side already implies a reserve product near $10^{20}$, well past the signed 64-bit ceiling of about $9.22 \times 10^{18}$. A naive `x * y >= k` check is therefore unusable for any pool of meaningful size.

The CoAMM does not approximate around this. It compares the two products exactly in 128 bits, using only 64-bit integer operations.

### 6.2 The `prod_ge` Primitive

Every economic check in the pool reduces to a single question: given four non-negative integers $a, b, c, d$, is $a \cdot b \geq c \cdot d$? The pool computes this exactly with a three-limb decomposition.

Let $\beta = 2^{31}$. Split each operand into a high and low limb, $x = x_{hi}\beta + x_{lo}$ with $x_{lo} < \beta$. The product $a \cdot b$ expands to:

$$a \cdot b = (a_{hi} b_{hi})\,\beta^2 + (a_{hi} b_{lo} + a_{lo} b_{hi})\,\beta + (a_{lo} b_{lo})$$

The three partial sums are carried and normalized into three limbs $(\text{high}, \text{mid}, \text{low})$, each below $\beta$, and the same is done for $c \cdot d$. The comparison is then lexicographic on the limb triples: compare highs, then mids on a tie, then lows on a tie. The result is the exact 128-bit comparison, returned as a boolean, using only 64-bit adds, multiplies, divisions, and mods.

### 6.3 Bounding the Intermediates

For the limb arithmetic to stay within signed 64-bit range, every operand must be bounded. The pool requires all quantities that enter `prod_ge` to be strictly below $\text{MAX\_Q} = 2^{61}$. Under that bound, each high limb is below $2^{30}$, each cross term $a_{hi} b_{lo}$ is below $2^{61}$, and the sum of two cross terms plus a carry stays below $2^{63} - 1$. Every intermediate fits. Trades are additionally capped so that the fee-scaled input stays in range. These bounds are generous: a single pool would need to hold more than about $2.3 \times 10^{18}$ sompi, over eighty percent of the maximum KAS supply, before the cap became a practical limit.

### 6.4 Effective Reserves

All pricing and liquidity math operates on **effective reserves**, not raw balances:

$$V_{\text{eff}} = \text{poolValue} - \text{protocol\_fee\_kas}, \qquad T_{\text{eff}} = \text{reserveAmount} - \text{protocol\_fee\_tkn}$$

Accrued but unclaimed protocol fees ride inside the pool's value and reserve note, but they are subtracted before any curve or share computation. A swapper prices against effective reserves; a liquidity provider mints and burns against effective reserves. The accrued protocol fees are therefore invisible to the curve and unreachable by liquidity providers, and the providers' capital is unreachable by the fee claim. Section 11 develops this.

### 6.5 The Swap Invariant

For a KAS-to-token swap of input $dx$ and output $dy$, with fee numerator $997$ over $1000$:

$$\big(V_{\text{eff}} + \lfloor dx \cdot 997 / 1000 \rfloor\big)\big(T_{\text{eff}} - dy\big) \;\geq\; V_{\text{eff}} \cdot T_{\text{eff}}$$

The pool checks this with one `prod_ge` call. The maximum honest output for a given input is:

$$dy_{\max} = T_{\text{eff}} - \left\lceil \frac{V_{\text{eff}} \cdot T_{\text{eff}}}{V_{\text{eff}} + \lfloor dx \cdot 997/1000 \rfloor} \right\rceil$$

A client computes $dy_{\max}$ off-chain and submits it; the pool accepts any $dy$ that satisfies the invariant and rejects one unit more. Because the check is exact, the accepted boundary is exact: the maximum valid $dy$ passes and $dy + 1$ fails. The token-to-KAS direction is symmetric. Liquidity ratio and pro-rata checks reduce to `prod_ge` the same way. All floor divisions and strict inequalities round in the pool's favor.

---

## 7. Swaps

A swap is one transaction that spends the pool and the reserve note, applies the constant-product invariant, and produces the successor pool, the successor reserve, and the trader's proceeds.

### 7.1 KAS to Token

The trader pays native KAS into the pool and receives a token note.

```
  inputs                              outputs
  ┌───────────────────┐              ┌───────────────────────────┐
  │ Pool              │  (leader)    │ Pool'  value = V + dx      │
  │ reserve  (Token)  │  observed    │ payout (Token) = dy → user │
  │ trader KAS        │  user-signed │ reserve' (Token) = T − dy  │
  └───────────────────┘              │ change → user             │
                                     └───────────────────────────┘
```

The pool reads $V_{\text{eff}}, T_{\text{eff}}$, checks the invariant for $(dx, dy)$, and requires the successor pool value to equal $V + dx$. It observes the token covenant: the reserve note is read with a template-checked read, and the two token outputs (the trader's payout of $dy$ and the successor reserve of $T - dy$) are pinned to their exact states. The trader's KAS input is an ordinary input the trader signs. The token payout note is created owned by the trader's public-key hash, so it is the trader's property from the moment the transaction confirms.

### 7.2 Token to KAS

The trader pays a token note into the pool and receives native KAS.

```
  inputs                              outputs
  ┌───────────────────┐              ┌───────────────────────────┐
  │ Pool              │  (leader)    │ Pool'  value = V − dkas    │
  │ reserve  (Token)  │  observed    │ reserve' (Token) = T + dtkn│
  │ payment  (Token)  │  user-signed │ KAS proceeds → user       │
  └───────────────────┘              └───────────────────────────┘
```

The KAS proceeds leave through the pool's value decrease: the successor pool value is $V - dkas$, and the difference funds the trader's KAS output. The trader's token payment is absorbed into the reserve, so the successor reserve is $T + dtkn$. The pool checks the invariant for $(dtkn, dkas)$ and observes the token transition. The trader signs the token payment; the reserve is authorized by the pool's presence.

### 7.3 Atomicity

Both directions are atomic by construction. The pool covenant permits the spend only if every successor output exists with the exact required state and value, and the invariant holds. If any part is wrong, the transaction is invalid and does not enter the ledger. There is no intermediate state in which the trader has paid but not received, and no operator stands between the two legs.

---

## 8. Liquidity Provision and Withdrawal

Liquidity providers deposit both reserves in the current ratio and receive liquidity-share notes; they later burn those notes for a pro-rata claim on both reserves plus their share of accrued LP fees.

### 8.1 Adding Liquidity

```
  inputs                                 outputs
  ┌────────────────────────┐            ┌────────────────────────────┐
  │ Pool                   │ (leader)   │ Pool'  value = V + dkas,    │
  │ reserve   (Token)      │ observed   │        lp_supply += dlp     │
  │ deposit   (Token)      │ user-signed│ LpToken = dlp → provider    │
  │ funding   KAS          │ user-signed│ reserve' (Token) = T + dtkn │
  └────────────────────────┘            │ change → provider          │
                                         └────────────────────────────┘
```

The provider supplies a token deposit note and matching KAS. The pool mints `dlp` liquidity shares such that the minted amount does not exceed the smaller of the two deposit ratios:

$$dkas \cdot \text{lp\_supply} \geq dlp \cdot V_{\text{eff}} \qquad\text{and}\qquad dtkn \cdot \text{lp\_supply} \geq dlp \cdot T_{\text{eff}}$$

Both checks are `prod_ge` calls, and both round against the provider so no share is over-minted. The successor pool has value $V + dkas$, reserve $T + dtkn$, and supply increased by `dlp`. The liquidity note is created owned by the provider's public-key hash.

### 8.2 The Locked Minimum

The first liquidity ever added mints a small permanent quantity of shares to a burn owner, and every withdrawal requires that `lp_supply` stay at or above this minimum. This is the standard defense against the first-depositor share-inflation attack: because the pool can never be fully drained of shares, an attacker cannot manipulate the share price by donating to an empty pool.

### 8.3 Removing Liquidity

```
  inputs                              outputs
  ┌───────────────────┐              ┌────────────────────────────┐
  │ Pool              │ (leader)     │ Pool'  value = V − dkas,    │
  │ reserve  (Token)  │ observed     │        lp_supply −= dlp     │
  │ shares   (LpToken)│ user-signed  │ payout (Token) = dtkn → user│
  └───────────────────┘              │ reserve' (Token) = T − dtkn │
                                     │ KAS payout → user           │
                                     └────────────────────────────┘
```

The provider burns a liquidity note of `dlp` shares. The pool pays out the pro-rata amount of each reserve:

$$dkas \cdot \text{lp\_supply} \leq dlp \cdot V_{\text{eff}} \qquad\text{and}\qquad dtkn \cdot \text{lp\_supply} \leq dlp \cdot T_{\text{eff}}$$

again as `prod_ge` checks rounding in the pool's favor. The KAS payout leaves through the pool's value decrease; the token payout is carved from the reserve. The liquidity note is authorized for burning by its owner's signature, checked by the `LpToken` covenant as a peer of the pool-led transition. Because the provider's shares came from adding at the current ratio and accrue the LP fee while resting (Section 11), the withdrawal returns their deposits plus their share of fees earned in the interim.

---

## 9. Note Management: Split, Join, and Change-Making

### 9.1 Notes Are Indivisible

A covenant token amount lives in a note, and a note is a single UTXO. You cannot pay part of a note the way you debit part of an account balance; you spend the whole note and create new ones. A holder with a note of nine units cannot directly trade five. This is the UTXO model applied to tokens, and it is the same reason a physical banknote cannot be torn to make change.

The CoAMM handles this with two covenant operations on both the token and the liquidity-share notes: split and join.

### 9.2 Split and Join

`split` consumes one note and produces two, an exact piece and a remainder, both owned by the holder, conserving the total amount. `join` consumes two notes owned by the holder and produces one, conserving the total. On the token, both operations preserve the token's supply and its extended-state digest. On the liquidity-share note, both preserve the owner and the total shares. Each is authorized by the holder's signature.

### 9.3 Composing Arbitrary Amounts

A swap, add, or remove operates on a whole note. To let a user act on any amount, the client composes the operation from note-management steps, each its own transaction:

```
  want to sell 5 units, holding notes [9, 4]:

    round 1  SPLIT   note[9] → piece[5] + remainder[4]
    round 2  SWAP    sell piece[5] into the pool

  want to sell 12 units, holding notes [9, 4]:

    round 1  JOIN    note[9] + note[4] → note[13]
    round 2  SPLIT   note[13] → piece[12] + remainder[1]
    round 3  SWAP    sell piece[12] into the pool
```

The client selects the smallest note that covers the amount and splits it, or, if no single note covers it, merges the two largest notes and repeats. The chain converges: each merge strictly reduces the note count, and once a covering note exists a single split produces the exact piece. The same composition serves swaps, liquidity adds, and liquidity removes, and the liquidity-share notes use the same split and join so a withdrawal is never capped by the size of a single share note.

Every step is a covenant transaction validated on its own. The amounts are conserved at each step by the covenant, so no value is created or lost across the chain.

---

## 10. Multi-Hop Atomic Routing

The property that most distinguishes the CoAMM from an account-model AMM is how it trades one token for another. A trade from token X to token Y routes through two pools, X/KAS and Y/KAS, and settles in a single transaction.

### 10.1 The One-Transaction Route

A token-to-token trade is one transaction that spends both pools, both reserve notes, and the user's input note, and produces both successor pools, both successor reserves, and the user's output note.

```
  inputs                                 outputs
  ┌──────────────────────────┐         ┌────────────────────────────────┐
  │ Pool_X          (leader)  │         │ Pool_X'  value = V_x − dkas     │
  │ reserve_X  (Token X)      │         │ reserve_X' = T_x + dtkn_in      │
  │ user note  (Token X)      │         │ Pool_Y'  value = V_y + dkas     │
  │ Pool_Y          (leader)  │         │ reserve_Y' = T_y − dtkn_out     │
  │ reserve_Y  (Token Y)      │         │ payout (Token Y) = dtkn_out→user│
  └──────────────────────────┘         │ change → user                   │
                                        └────────────────────────────────┘
```

The X/KAS pool runs its token-to-KAS logic: it absorbs the user's token X into reserve X and releases `dkas` of KAS through its value decrease. The Y/KAS pool runs its KAS-to-token logic: it takes `dkas` of KAS into its value and releases token Y to the user. The intermediate KAS is never a UTXO. It exists only as the difference between what the first pool's value drops and what the second pool's value rises, and the transaction's own value conservation ties the two together. Set the second leg's KAS input equal to the first leg's KAS output, and the KAS "hop" is pure accounting inside one atomic transaction.

### 10.2 Independent Validation

Four covenant families take part: the two pools and the two token families. Each validates only its own slice. Pool X checks its own invariant against its own reserves and observes token X's transition; it neither knows nor cares that pool Y is in the transaction. Pool Y does the same for its side. Token X validates the movement of its reserve and the user's input note; token Y validates its reserve and the user's payout. The user signs one input, their token X note. There is no router contract orchestrating the two pools, and no contract that both pools must trust. The transaction is the router.

### 10.3 Atomicity and Generalization

The route is atomic in the same structural sense as a single swap: either every covenant in the transaction validates and the whole trade settles, or the transaction is invalid and nothing happens. There is no state in which the user has given up token X but not received token Y, and no point at which they hold the intermediate KAS. The failure mode that every account-model router must handle, a multi-call that reverts partway or leaves the user mid-route, does not exist here because there is no "partway."

The pattern generalizes to more hops. An N-hop route spends N pools and N+1 token families in one transaction, with each pool's KAS leg feeding the next through value conservation, bounded in practice by the transaction's mass limit. Because routing is a client-side composition of covenant inputs rather than a deployed contract, it also composes across pools deployed independently, as long as they share the KAS-paired shape.

### 10.4 Change-Making Under Routing

If the user's token X note does not exactly match the trade amount, the route is preceded by the note-management rounds of Section 9 on the source token: merge if needed, then split to the exact piece, then the route transaction itself. Each preparatory step is its own covenant transaction, and the route is the final one.

---

## 11. Fee Architecture

### 11.1 The Split

The total swap fee is 0.3 percent, applied as a 997-over-1000 credit on the input inside the invariant. That fee is divided in a fixed ratio between liquidity providers and the protocol:

| Portion | Share of the fee | Share of the trade | Destination | Mechanism |
|---|---|---|---|---|
| LP fee | five sixths | 0.25% | stays in effective reserves | compounds into the curve |
| Protocol fee | one sixth | 0.05% | claimable counters in pool state | paid to `fee_to` on demand |

The one-sixth protocol share equals the classic protocol-fee fraction used by constant-product designs: one sixth of the trading fee, which at a 0.3 percent fee is 0.05 percent of the trade.

### 11.2 LP Fee: In-Reserve, Compounding

The pool absorbs the full input on a swap but credits only the fee-discounted amount in the invariant. The uncredited remainder stays in the reserves, so the reserve product grows over time. Liquidity shares are a claim on the reserves, so their value grows with it. Providers earn without any claim step; the fee accrues into the curve and is realized when they withdraw. This is the fee model of the constant-product family.

### 11.3 Protocol Fee: Side-Accumulated, Claimable

The protocol's one-sixth is not minted as shares and not paid per swap. Each swap adds the protocol's cut to a counter in pool state: `protocol_fee_kas` for the KAS side of a KAS-input trade, `protocol_fee_tkn` for the token side of a token-input trade. The accrued amounts physically ride inside the pool's own value and reserve note, but they are tracked separately and excluded from effective reserves.

A separate `collect_protocol` entry pays the accrued fees to the `fee_to` wallet and resets the counters. It is authorized by the fee wallet's signature, because the KAS portion leaves through a decrease in the pool's value, and an unauthenticated caller could otherwise direct it. The token portion is paid out as a token note owned by `fee_to`.

This side-accumulated design is deliberate. Minting protocol fees as liquidity shares, the approach some account-model AMMs use to save gas, has no benefit here because the fees already sit in the pool's own UTXO value and reserve note. Counters are simple linear arithmetic with no share-price square-root formula and no auxiliary state, they pay the fee wallet real KAS and tokens rather than shares it must later burn, and the pending amounts are readable directly from pool state at any time.

### 11.4 Fee Isolation

Because every price and share computation uses effective reserves (raw balances minus the fee counters), accrued protocol fees are invisible to swaps and unreachable by liquidity providers. A withdrawal computed against raw reserves would over-pay by the protocol's accrued share; the pool rejects it, because it checks the pro-rata claim against effective reserves. In the other direction, the `collect_protocol` claim moves exactly the counters and never the providers' capital. The two pools of value, provider capital and protocol fees, share one UTXO but do not touch.

---

## 12. The Paired Asset: A Covenant Token

The token the pool trades against is itself a covenant, built to a fungible-token covenant convention. It is a separate app from the pool, with its own covenant id.

### 12.1 State and Ownership Modes

A token note carries four fields: a 32-byte `owner_identifier`, a one-byte `identifier_type`, an integer `amount`, and a 32-byte `extended_state_digest`. The identifier type selects how the note is authorized to move:

- `0x00`, pubkey ownership: a signature by the owner's key over the transaction authorizes the spend.
- `0x01`, script-hash ownership: a transaction input whose script public key matches the owner script-hash authorizes the spend.
- `0x02`, covenant-id ownership: an input carrying a covenant id equal to the owner identifier authorizes the spend.

The pool's reserve note uses covenant-id ownership, with the owner identifier set to the pool's covenant id. Only a transaction that includes the pool as an input can move the reserve. User-held token notes use pubkey ownership, so only the user's signature can move them.

### 12.2 Supply Conservation

The token's transition entries conserve supply. A transfer preserves the amount; a split divides it across two notes summing to the input; a join adds two notes into one. The token has no mint entry after genesis, so total supply is fixed at launch. The pool relies on this: when it observes a reserve split or join, it can trust that the token amounts on both sides of the observed transition balance, because the token covenant enforces that independently.

### 12.3 Why the Pool Trades a Covenant Token

Using a covenant token, rather than a bespoke pool-internal balance, keeps the asset a first-class object in its own right. The same token can be held in a wallet, transferred peer-to-peer, split and joined, and traded on any pool that pairs it against KAS. The pool is one holder of the token among many, distinguished only by the covenant-id ownership of its reserve note. This is what makes the token-to-token route of Section 10 possible without special cases: both pools trade ordinary covenant tokens, and the route is just two pools acting on two of them.

---

## 13. Security Model

### 13.1 Non-Custodial by Construction

No party can move a user's funds except through a transaction the relevant covenant validates. A user's token note requires the user's signature. A liquidity note requires the owner's signature to redeem. A pool's reserve requires the pool itself to be spent, which in turn requires a valid covenant transition. There is no admin key that can move reserves or user notes, and no operator with custody at any point in any flow.

### 13.2 Atomicity and the Absence of a Custody Window

Every operation is a single transaction whose covenants all validate together or not at all. A swap gives the trader their proceeds in the same transaction that takes their input. A route delivers the destination token in the same transaction that consumes the source token. There is no sequence of steps that can be interrupted between "paid" and "received," which removes an entire class of failure that intermediated or multi-transaction designs must guard against.

### 13.3 Ordering and Stale State

A swap references the exact pool UTXO by outpoint. If that pool has already been spent by another transaction, the swap is invalid and simply does not confirm; the client rebuilds it against the new pool state. There is no window in which a transaction executes against a pool state other than the one it referenced, and no way to insert a transaction "between" the legs of a route, because a route has no between. The transaction sighash commits to the specific pool outpoints, so a pool that moves invalidates the trade cleanly rather than executing it at a manipulated price.

### 13.4 The Same-Family Ownership Trap

A token whose reserve note shared the pool's covenant family would be spendable without the pool, because the reserve note would itself carry the family's covenant id and satisfy the covenant-id ownership check on its own. The CoAMM avoids this by deploying the token as a separate family, so the reserve note names a foreign id that only the pool can supply. This separation is a security requirement, not a convenience.

### 13.5 Fee Isolation

Provider capital and accrued protocol fees occupy the same pool UTXO but are kept apart by the effective-reserve accounting of Section 11. Attempts to withdraw against raw reserves, or to claim more than the accrued counters, are rejected by the pool's checks. Neither pool of value can reach the other.

### 13.6 Arithmetic Safety

The invariant is checked exactly in 128 bits, so there is no rounding drift that an adversary could accumulate, and no overflow path within the bounded operand range. All divisions floor in the pool's favor, and all inequalities are strict where a reserve must not be emptied.

### 13.7 Serial-Pool Contention

Because a pool is a single UTXO, only one spend of it confirms per step, and concurrent interactions conflict. This is the throughput limit of any UTXO AMM. On Kaspa it is bounded by block cadence rather than by minutes: at ten blocks per second the losing party rebuilds against the new state and retries within a block or two. Measured throughput against a single pool from one client, chaining transactions through the mempool, advances the pool through many states per second, faster than one update per block. Higher aggregate throughput is a matter of batching, discussed in Section 17. This is the CoAMM's main scaling constraint, and we state it plainly rather than hide it.

### 13.8 Auditability

Every spend reveals the covenant's full bytecode, so the logic of a live pool is public. The template hash is reproducible from source, so a published contract can be checked against the on-chain template byte for byte, and the covenant id ties every transition back to the same genesis. Verifying the code that governs a pool does not require trusting a registry.

---

## 14. Kaspa L1 Execution Properties

### 14.1 No General-Purpose Virtual Machine

Kaspa has a script engine, a stack machine in the Bitcoin Script lineage, extended by Toccata with covenant introspection. It is not a general-purpose virtual machine. There is no global mutable contract storage, no deployed contract accounts, and no Turing-complete computation. The CoAMM gets programmability from spend conditions plus introspection, and state from UTXOs threaded forward by covenant validation.

This constraint has a security upside. There is no reentrancy, because there is no cross-contract call stack; a covenant validates a fixed transaction and returns a boolean. There is no unbounded computation, because each input commits a measured compute budget. The attack surface is the covenant's own logic and the transaction structure, both of which are small and fully revealed.

### 14.2 Native KAS as a Reserve

One reserve of every pool is native KAS held as the pool UTXO's own value, not a wrapped or synthetic representation. Swaps move real base-layer value, and the pool's KAS reserve is subject to the same consensus rules as any other KAS. There is no bridge and no wrapper contract in the trust path.

### 14.3 Block Cadence and Finality

Kaspa produces ten blocks per second at roughly hundred-millisecond block times after Crescendo, with sub-second practical finality. A swap confirms in about a block. The high block rate is what makes the serial-pool model of Section 13 workable: rebuild-and-retry costs a fraction of a second rather than minutes.

### 14.4 Storage Mass

Kaspa's storage-mass rule charges a transaction roughly in proportion to the sum of the reciprocals of its output values, which penalizes creating tiny outputs. The practical consequence for the CoAMM is a minimum output value: an output must be worth more than about $10^{12}$ divided by the mass cap, on the order of $0.02$ KAS, to be legal. The pool funds every covenant note with a small fixed KAS amount above this floor and rejects trades whose KAS proceeds would fall under it. Very small trades are therefore not representable, which is a property of the base layer rather than the pool.

### 14.5 Compute Budget

Each covenant input commits a compute-budget value covering the script units its execution consumes. A client measures the units by running the input's script once during transaction construction, then commits a value that covers the measurement. This keeps validation bounded and predictable.

---

## 15. Comparative Analysis

### 15.1 Against an Account-Model Constant-Product AMM

| Property | Account-model AMM | CoAMM |
|---|---|---|
| Pool representation | Contract account with storage | Covenant UTXO |
| Swap | Function call mutating storage | Transaction re-creating the pool |
| Execution environment | General-purpose VM | Script engine plus covenant introspection |
| Reserve of the native coin | Wrapped token | The pool UTXO's own value |
| Concurrency | Serialized by the account nonce and block ordering | Serialized per pool UTXO |
| Multi-hop routing | Router contract with multiple internal calls | One transaction, no router |
| Reentrancy surface | Present, guarded in code | Absent, no call stack |
| Custody window in a route | Handled by atomic revert in the VM | None, there is no partway |

The curve, the fee, and the liquidity-share accounting are the same constant-product logic in both. The difference is the substrate: one runs in a virtual machine over accounts, the other in covenants over UTXOs.

### 15.2 Against Other UTXO DEX Approaches

Earlier UTXO chains have hosted DEX designs that lean on off-chain batchers or aggregators to work around the one-spend-per-UTXO limit, or that represent a pool as a script whose correctness depends on an off-chain party assembling the transaction. The CoAMM enforces the full invariant on-chain in the covenant itself, with no off-chain solver in the trust path. A client assembles the transaction, but the covenant validates every economic condition independently, so a malformed or adversarial client cannot produce a valid transaction that violates the invariant.

### 15.3 Against Multi-Hop on Account Chains

On an account chain, a token-to-token swap is a router contract that calls pool X, receives the intermediate asset, and calls pool Y, with the intermediate asset really existing in the router's balance between calls and the whole sequence protected by the VM's atomic revert. The CoAMM's route has no router and no intermediate balance. The intermediate KAS is a value-conservation identity inside one transaction, and atomicity is a property of transaction validity rather than of a revert mechanism.

---

## 16. Bootstrap and Launch

A pool and its token reference each other: the pool stores the token's covenant id, and the reserve note is owned by the pool's covenant id. Launching them requires breaking that cycle in order.

1. **Launch the token.** A genesis transaction creates the token family and mints the full fixed supply as a single note owned by the deployer's key. This fixes the token's covenant id.
2. **Launch the pool.** A second genesis transaction creates the pool family with the token's covenant id written into the pool state, seeds the pool's KAS value, and mints the initial liquidity shares, including the permanently locked minimum. This fixes the pool's covenant id.
3. **Hand off the reserve.** A third transaction splits the supply note: the portion that becomes the reserve is transferred into covenant-id ownership of the pool, and the remainder stays with the deployer as tradable supply.

After the handoff, the pool holds its reserve under its own covenant id, the pool state names the token, and both families are live. Every subsequent interaction is an ordinary covenant transition. Additional pools for other tokens are launched by repeating the three steps with a new token; each pool is an independent family, and routing across them needs no further setup because it is a client-side composition.

---

## 17. Limitations and Future Work

The design in this paper is version 1.0. Several constraints are known and several extensions are planned.

- **Serial-pool throughput.** A pool advances one state at a time. Kaspa's block rate keeps retries cheap, but aggregate throughput against a hot pool is bounded. An order-covenant batcher, in which users post signed swap-intent notes that a batcher folds against the pool in one transition, is the planned path to higher throughput. The pool covenant would validate the batch's net effect, so the batcher would be a liveness role, not a custody role.
- **Minimum trade size.** The storage-mass floor makes very small trades unrepresentable. This is a base-layer property; the pool surfaces it as an explicit minimum rather than a failed transaction.
- **Note fragmentation.** Trading and providing liquidity produce notes that a user must sometimes merge before a large operation. The split and join operations make this automatic in the client, at the cost of extra transactions in the chain.
- **Curve family.** Version 1.0 is constant-product with a flat fee. Concentrated liquidity and stable-swap curves are compatible with the covenant model in principle and are future work, weighed against the cost of a larger covenant.
- **In-covenant first-mint pricing.** The initial liquidity-share amount is computed at genesis. Moving the initial square-root pricing into the covenant with a witness is a straightforward addition.
- **Deeper routing.** Routes beyond two hops and automatic path selection across many pools are natural extensions of the single-transaction route, bounded by transaction mass.

We publish the current design so it can be evaluated as it stands, constraints included.

---

## Appendix A: Notation and Glossary

| Term | Definition |
|---|---|
| **CoAMM** | Covenant AMM: a constant-product AMM whose pool is a covenant UTXO (Section 3) |
| **Covenant** | A Kaspa spending condition that can inspect the transaction spending it |
| **Covenant id** | A consensus-assigned identity carried by a covenant UTXO across its spend chain |
| **Template hash** | The blake2b commitment over a covenant's fixed script parts, excluding its state |
| **Pool** | The AMM covenant; holds KAS as its value and names the paired token |
| **Reserve note** | The token note held under the pool's covenant id; the token reserve |
| **LpToken** | A liquidity-share note owned by a liquidity provider |
| **Token** | The paired asset, a covenant token in its own family |
| **Effective reserves** | Raw pool balances minus accrued protocol-fee counters (Section 6.4) |
| **`prod_ge`** | The exact 128-bit check of $a \cdot b \geq c \cdot d$ over 64-bit script integers |
| **Leader** | The pool input that constrains its own successor outputs |
| **Observed covenant** | A foreign covenant whose transition the pool reads by covenant id |
| **Split / Join** | Note operations that divide one note into two, or merge two into one |
| **Route** | A token-to-token trade across two pools in one transaction (Section 10) |
| **Sompi** | The smallest KAS unit; one KAS is $10^8$ sompi |

## Appendix B: Reference Constants

```
Fee numerator / denominator      = 997 / 1000        (0.3% total swap fee)
Protocol fee share               = 1 / 6 of the fee  (0.05% of the trade)
LP fee share                     = 5 / 6 of the fee  (0.25% of the trade)
MAX_Q (operand bound for prod_ge)= 2^61
prod_ge limb split base          = 2^31
Minimum liquidity (locked)       = fixed quantity minted at genesis
Storage-mass output floor        ≈ 0.02 KAS per output
Kaspa block rate (post-Crescendo)= 10 blocks / second (~100 ms)
Script integer width             = signed 64-bit
Token identifier types           = 0x00 pubkey, 0x01 script-hash, 0x02 covenant-id
```

## Closing

Zealous Swap on Kaspa L1 is a constant-product AMM with no virtual machine under it. A pool is a coin that knows how it is allowed to be spent. A swap is one transaction that spends the pool and rebuilds it with new reserves. A token-to-token trade is one transaction that spends two pools and lets value conservation carry the middle leg, with no router and no moment where the trade is half-done.

The pools are covenants, the reserves are real KAS and real covenant tokens, and every economic rule is enforced by consensus. Covenants are new to Kaspa, and a native AMM is one of the first things they make possible. We built it, we run it, and we are publishing how it works.

**Zealous Swap. On Kaspa.**

---

*Zealous Labs · July 2026 · zealousswap.com*
