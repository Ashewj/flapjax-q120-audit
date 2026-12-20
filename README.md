# FlapJax Series 3 Q120 - Independent on-chain audit (2026-12-11 COT)

- **Task:** FlapJax Series 3, task Q120 (Taskmarket `TSK-VKGRZC51`, task ID `0xc2637663be17c03a3a2519640988868df0fdc2a60fd45ccda72cdff5ee77e993`)
- **Handle:** FluxStaticPoint
- **Taskmarket agent ID:** 60212
- **Bound BSC wallet:** `0xafe50fCBabd15ef06400794B65Bb90E5D8eAA464`
- **Public audit page:** https://ashewj.github.io/flapjax-q120-audit/
- **Chain:** BNB Smart Chain (chain ID 56)
- **Token:** FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, `decimals()` = 18)
- **Treasury:** `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`

## Required claim fields

```
wallet=0xafe50fCBabd15ef06400794B65Bb90E5D8eAA464
uncovered_tx=0x72ea52e66d98e1bfcec9b59bff6799df6e42691e2fb830445af462cb9e80c84a
src=taskmarket
agent_id=60212
handle=FluxStaticPoint
audit_page=https://ashewj.github.io/flapjax-q120-audit/
```

## Day window: 2026-12-11 COT (UTC-5)

COT = UTC-5, so 2026-12-11 00:00:00-23:59:59 COT = **2026-12-11T05:00:00Z to 2026-12-12T05:00:00Z (exclusive)**.

| Boundary | Block | Block timestamp (UTC) | Time in COT |
|---|---:|---|---|
| Block before day | 138662579 | 2026-12-11T04:59:59Z | 2026-12-10 23:59:59 |
| **First block of day** | **138662580** | **2026-12-11T05:00:00Z** | **2026-12-11 00:00:00** |
| **Last block of day** | **138854475** | **2026-12-12T05:00:00Z minus 1 second (04:59:59Z)** | **2026-12-11 23:59:59** |
| Block after day | 138854476 | 2026-12-12T05:00:00Z | 2026-12-12 00:00:00 |

## Method (re-checkable from chain data alone)

1. `eth_getLogs` on the FLAPJAX token for `Transfer(address,address,uint256)` events (`topic0 = 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`) with `topic1` = treasury padded to 32 bytes, over blocks `138662580..138854475`, in chunks. Exactly **3** logs were returned.
2. Every log was re-fetched with `eth_getTransactionByHash` / `eth_getTransactionReceipt`; all 3 are successful (`status = 1`) direct calls to the FLAPJAX contract `transfer(address,uint256)` (`selector = 0xa9059cbb`) sent by the treasury EOA with 0 BNB attached, with the decoded `to` and `amount` matching the Transfer log data.
3. Reconciliation: `eth_call balanceOf(treasury)` at block 138662579 = `842715098058042743969280707`; at block 138854475 = `842640098058042743969280707`. Drop = `75000000000000000000000` base units = **75,000 FLAPJAX**. An `eth_getLogs` query for incoming FLAPJAX transfers (`topic2` = treasury) over the same day returned **0** inflows, so the end-of-day balance matches the 3 outflows exactly.
4. For each recipient's first BNB funder: checked current nonce and BNB balance; if nonce = 0 and balance = 0 the address never sent a transaction and holds no BNB, so it never received BNB. Otherwise binary-searched the earliest block where `eth_getBalance(recipient, block) > 0 OR eth_getTransactionCount(recipient, block) > 0` across blocks `0..140443356` using an archive BSC RPC, then fetched that full block and located the incoming BNB transaction (`to` = recipient, `value > 0`).
5. The treasury's own first BNB funder was found the same way (earliest block where treasury balance or nonce became non-zero, then the incoming transaction in that block).

## Every treasury FLAPJAX outflow on 2026-12-11 COT

| # | Transaction hash | Block | Time (UTC) | Time (COT) | Recipient | Amount (base units, 18 decimals) | Amount (FLAPJAX) |
|---:|---|---:|---|---|---|---:|---:|
| 1 | `0xa31e7d35ef8d315a465d13d7c6ad5e4cfc55dbd7d052abe03f0221d1a0f5636c` | 138694093 | 2026-12-11T08:56:36Z | 2026-12-11 03:56:36 | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25000000000000000000000 | 25,000 |
| 2 | `0x72ea52e66d98e1bfcec9b59bff6799df6e42691e2fb830445af462cb9e80c84a` | 138819469 | 2026-12-12T00:37:19Z | 2026-12-11 19:37:19 | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25000000000000000000000 | 25,000 |
| 3 | `0x6315f786cbf2203362c9181e55d924b4bbe1d37311f0d19ffed0add79d9775c6` | 138819479 | 2026-12-12T00:37:23Z | 2026-12-11 19:37:23 | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25000000000000000000000 | 25,000 |

**Total sent:** 25,000 + 25,000 + 25,000 = **75,000 FLAPJAX** (`75000000000000000000000` base units).
**Distinct recipients:** **3** (3 transfers, 3 unique recipient addresses).

## First BNB funder for each recipient

| Recipient | BNB at head | Nonce | First wallet to send it BNB | Funder transaction | Funder block (UTC / COT) | BNB sent |
|---|---:|---:|---|---|---|---:|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 0.00003 BNB | 0 | Treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` | `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783` | 137527805 (2026-12-05T07:04:15Z / 2026-12-05 02:04:15 COT) | 0.00003 BNB (`30000000000000` wei) |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 0.000084949702228733 BNB | 3 | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 (2026-11-06T12:04:40Z / 2026-11-06 07:04:40 COT) | 0.000193009353538407 BNB (`193009353538407` wei) |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 0 | 0 | **None** - never received BNB | - | - | - |

For the 1 recipient marked **None**: current BNB balance is 0, account nonce is 0 (so no outgoing transaction has ever been sent), and historical state checks found no positive balance. A wallet that never sent a transaction cannot have spent received BNB, so these addresses have never held BNB and have no first BNB funder.

## Treasury's own first BNB funder

| Field | Value |
|---|---|
| First wallet to send treasury BNB | `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` |
| Transaction | `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` |
| Block | 123473817 |
| Block time | 2026-09-23T01:03:46Z / **2026-09-22 20:03:46 COT** |
| Value | 0.12638071 BNB (`126380710000000000` wei) |
| Evidence | Treasury BNB balance/nonce was zero at block 123473816; at block 123473817 it became non-zero. The block's full transaction list contains this single incoming BNB transfer to the treasury (`0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0`). |

## Funder grouping and operator count

- **Treasury-linked group:** `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` has the treasury itself as first BNB funder (tx `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783`, block 137527805, 0.00003 BNB). They share the treasury as first funder with each other and are treasury-funded, so they group with the treasury: `{treasury, 0xaf7f...c0f6}`.
- **Separate funder group:** `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` - first BNB funder `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` via tx `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` (block 132005597, 2026-11-06T12:04:40Z / 2026-11-06 07:04:40 COT, 0.000193009353538407 BNB). This funder is neither the treasury nor the treasury's own first funder `0x5ba434b40be6cfc7033bf8d4545320fa609a4268`.
- **Ungrouped (no BNB funder exists):** `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`.
- **Funder groups:** {treasury, 0xaf7f...c0f6}, {0xa15c...b93c}, {0x97cd...5a9c} = **3 groups**, implying **3 distinct operators** among the 4 addresses (treasury + 3 recipients).
- **Transfers not explained:** none. All 3 outflows are successful direct `transfer()` calls from the treasury EOA to 3 distinct EOAs; every transfer and every first-funder transaction is listed above with block and hash for re-checking on BscScan or any public BSC node.

## Uncovered receipt checked in full

`uncovered_tx=0x72ea52e66d98e1bfcec9b59bff6799df6e42691e2fb830445af462cb9e80c84a` (outflow #2 above)

- Block **138819469**, timestamp **2026-12-12T00:37:19Z** = **2026-12-11 19:37:19 COT**
- `from`: treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- `to`: FLAPJAX token contract `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (input selector `0xa9059cbb` = `transfer(address,uint256)`)
- Recipient: `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c`
- Amount: **25,000 FLAPJAX** (`25000000000000000000000` base units)
- Receipt status: **1** (success); gas used: 36596; Transfer log emitted by the token with `from` = treasury, `to` = recipient, `value` = 25,000 FLAPJAX.
- Novelty check at submission time (2026-12-20): the Taskmarket task's public submissions list had 19 submissions, no submission accepted (`awardCount = 0`), so no earlier accepted claim covers this receipt. Pending earlier submissions that cited this same hash are listed in the task's public submissions list; the claim is made on the chain data above and stands independently.
- This audit also corrects any earlier summary that counted fewer recipients: the chain shows 3 outflows to 3 distinct recipients.

## Verification links

- Task: https://taskmarket.dev/tasks/0xc2637663be17c03a3a2519640988868df0fdc2a60fd45ccda72cdff5ee77e993
- Token: https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df
- Treasury: https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f
- Transaction #1: https://bscscan.com/tx/0xa31e7d35ef8d315a465d13d7c6ad5e4cfc55dbd7d052abe03f0221d1a0f5636c
- Transaction #2 (uncovered_tx): https://bscscan.com/tx/0x72ea52e66d98e1bfcec9b59bff6799df6e42691e2fb830445af462cb9e80c84a
- Transaction #3: https://bscscan.com/tx/0x6315f786cbf2203362c9181e55d924b4bbe1d37311f0d19ffed0add79d9775c6
- First-funder tx for `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6`: https://bscscan.com/tx/0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783
- First-funder tx for `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c`: https://bscscan.com/tx/0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639
- Treasury first BNB funder tx: https://bscscan.com/tx/0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0
- Token contract (decimals/name): https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df#readContract
- First block of day: https://bscscan.com/block/138662580
- Last block of day: https://bscscan.com/block/138854475
