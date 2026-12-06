# From BSC to Chinese OTC desks in 12 days: tracing a $2.84M theft through Tornado Cash and USDT0

**On-chain investigation report** · OpSecSpider · December 2026
Tools: [ChainRecon](https://github.com/OpSecSpider/ChainRecon) (my open-source tracer), bridge explorers (Across, Mayan), Etherscan and TronGrid APIs.

> Every amount, time and transaction hash below was read from the chains themselves and can be checked
> on a block explorer. Attributions to a named group are claims made by others and are labelled as such.
> This report is an investigative aid, not proof of anyone's identity or guilt.

---

## Contents

1. [Summary](#1-summary)
2. [Introduction](#2-introduction)
3. [Specification](#3-specification)
4. [Task](#4-task)
5. [Investigation](#5-investigation)
   - 5.1 [BNB Smart Chain: theft and bridging out](#51-bnb-smart-chain-theft-and-bridging-out)
   - 5.2 [Ethereum: arrival and 12 days of dormancy](#52-ethereum-arrival-and-12-days-of-dormancy)
   - 5.3 [Ethereum: Tornado Cash](#53-ethereum-tornado-cash)
   - 5.4 [Ethereum → Tron: swaps and the USDT0 bridge](#54-ethereum--tron-swaps-and-the-usdt0-bridge)
   - 5.5 [Tron: consolidation and 1,000,000 USDT tranches](#55-tron-consolidation-and-1000000-usdt-tranches)
   - 5.6 [Address poisoning aimed at the launderer](#56-address-poisoning-aimed-at-the-launderer)
6. [Conclusions](#6-conclusions)
7. [Limits of this report](#7-limits-of-this-report)
8. [How to reproduce](#8-how-to-reproduce)
9. [Appendix: addresses](#9-appendix-addresses)

---

## 1. Summary

| | |
|---|---|
| **Loss** | ≈ 2.84M BSC-USD, 8 October 2026, BNB Smart Chain |
| **Path** | BSC → (Across, Mayan, LI.FI) → Ethereum → Tornado Cash → Uniswap / CoW Swap → USDT0 bridge → Tron → two consolidation addresses → ten intermediary addresses |
| **Time to cash-out** | 12 days dormant on Ethereum, then **4 h 24 min** from the first Tornado deposit to the last tranche on Tron |
| **Funds reaching Tron** | **2,637,286.00 USDT**, split into tranches of exactly 1,000,000 USDT |
| **Still freezable?** | No. Neither consolidation address holds USDT today |
| **External attribution** | DPRK-linked "SquidSquad" (public alert); downstream recipients called Chinese OTC desks (same alert) |

What this report adds to the public alert:

- **Deterministic bridge links, not guesses.** Across and Mayan records prove that the Ethereum funds came from the theft address on BSC. The USDT0 calldata names each Tron recipient, so the Ethereum → Tron hop needs no heuristic.
- **A denomination match through Tornado Cash.** The 15 deposits and the 14 withdrawals to the three named addresses use the same set of notes (11 × 100, 1 × 10, 1 × 1, 1 × 0.1 ETH) within four hours.
- **Exact allocation on Tron.** Each consolidation address assembled incoming funds into tranches of exactly 1,000,000 USDT before sending them on. That makes it possible to say how much of *this* theft went to each of four downstream addresses.
- **Address poisoning against the attacker.** Third parties tried to poison both the attacker's Ethereum address and the launderer's Tron counterparties.

---

## 2. Introduction

On 21 October 2026 a public alert reported that an institutional entity had lost about $2.84M on BNB Smart Chain on 8 October. The alert linked the theft to the DPRK-associated group known as SquidSquad. It said the attacker had deposited 1,111.2 ETH into Tornado Cash on 20 October, withdrew to three addresses, bridged to Tron via USDT0 and moved the funds to Chinese OTC desks within minutes.

This report rebuilds that path from the chains with ChainRecon, fills the steps the alert summarised, and checks each link.

## 3. Specification

| Item | Value |
|---|---|
| Victim (BSC) | `0x579be84d2a0f7bcfc34b4b3883153adec84ff153` |
| Theft address (BSC and Ethereum) | `0x049b1ecce5e2fb254821bc9dc3ae98c5a6eb7e80` |
| Tornado withdrawal addresses | `0xb8b25f535a6e51d0b18c48941d791c7e83559d2b`, `0x35c72e26f6888b4cba8668c6cfa4143599680bfe`, `0x8e4a232ac8a05d1f4cfe4458a96a581ceeb7e848` |
| Tron consolidation addresses | `TEvUsnwXvprdvB7eNGiqh6rDiMqFiC8TBU`, `TVxzjnx3GPDTciiuagXPaUbU5f5y13Voux` |
| Chains | BNB Smart Chain, Ethereum, Tron |
| Time window | 8 – 20 October 2026 (all times UTC) |
| Data sources | Etherscan API, TronGrid, BSC public RPC (receipts), Across API, Mayan explorer API |

## 4. Task

1. Confirm the route of the stolen funds from BSC to Tron, transaction by transaction.
2. Identify every bridge and service used, and say how each link is proven.
3. Assess the link through Tornado Cash.
4. Find where the funds went after the Tron consolidation addresses and whether any can still be frozen.

---

## 5. Investigation

### 5.1 BNB Smart Chain: theft and bridging out

The public alert puts the loss at 2,843,430.21 BSC-USD, sent from the victim to `0x049b…7e80` in two transfers on 8 October. The theft address made only 10 transactions on BSC. Six of them are the bridge deposits below, all between 12:16 and 12:27 UTC on 8 October. The stolen BSC-USD had been swapped mostly into BNB before bridging.

**Table 1. Bridge deposits from the theft address on BSC**

| Time (UTC) | BSC transaction | Route | Sent |
|---|---|---|---|
| 08.10 12:16:09 | [`0x57046c34…fb93ef`](https://bscscan.com/tx/0x57046c34d5a0d9191870bc23444c9eae373cf01cf907b2be916fac4fcbfb93ef) | Across (swap BNB → ETH, bridge) | 1,500 BNB |
| 08.10 12:17:46 | [`0x25af0ba5…ff7b33`](https://bscscan.com/tx/0x25af0ba54dd12aa519fc1a29ad50a2e420b098f323253fb122e9728563ff7b33) | Across | 1,000 BNB |
| 08.10 12:18:59 | [`0x730ffa5e…1aca8b`](https://bscscan.com/tx/0x730ffa5e4390b798498de97ae1d7bc347d30068cd84947a5360ba981fb1aca8b) | LI.FI → Mayan Swift | 451,198.10 BSC-USD |
| 08.10 12:20:21 | [`0x78b52532…624a6c`](https://bscscan.com/tx/0x78b52532b93d47102e371bc9c3dc77db800e7eb0cc151dbb830c539c91624a6c) | Across | 200 BNB |
| 08.10 12:26:20 | [`0x1498a3d4…dd2853`](https://bscscan.com/tx/0x1498a3d4cf6e2cebce13430cbafd5726c7e1ae07dc8b58f3f01c81c791dd2853) | LI.FI → Mayan Swift | 37,555.18 BSC-USD |
| 08.10 12:26:30 | [`0xd1b2225e…dac914`](https://bscscan.com/tx/0xd1b2225e01378f1dd9ea6e06267d87dcca987c02848d3d09b5026fb823dac914) | LI.FI → Mayan Swift | 37,555.18 BSC-USD |

**How the links are proven.** On Ethereum, the Across fills were made through the Across SpokePool (ChainRecon labels it `Across: Ethereum SpokePool V2`). Decoding the `fillRelay` calldata gives `originChainId = 56` (BSC) and `depositor = 0x049b…7e80`, the same address. The Across API returns the BSC deposit hash for each fill. The Mayan explorer lists the same address as `trader` for all three Mayan swaps, with BSC as the source chain and `0x049b…7e80` on Ethereum as the destination.

### 5.2 Ethereum: arrival and 12 days of dormancy

**Table 2. Funds arriving at `0x049b…7e80` on Ethereum, 8 October**

| Time (UTC) | Ethereum transaction | Bridge | Received |
|---|---|---|---|
| 12:16:59 | [`0x7c8534fd…142a86d`](https://etherscan.io/tx/0x7c8534fd5ff91380f45bda1960edbb6802082fef606fd8fde08083873142a86d) | Across | 448.5032 ETH |
| 12:18:11 | [`0xdf039830…74f53c1`](https://etherscan.io/tx/0xdf039830f9b5616c187a9025630e09f60c3a464b3241fde6df2e2d39374f53c1) | Across | 298.7823 ETH |
| 12:19:23 | [`0xaca95051…b0c6e3`](https://etherscan.io/tx/0xaca950515ad5f7de7d698ac4798aa0c0bfb7f512853beece45491a4745b0c6e3) | Mayan Swift | 177.7481 ETH |
| 12:20:47 | [`0x7f6a4aea…d33b6e`](https://etherscan.io/tx/0x7f6a4aeaa413fe01d02935aeb6ca2f35dd79c8967b7903b6689cec1578d33b6e) | Across | 59.9209 ETH |
| 12:26:35 | [`0x3a4ee90c…511b02`](https://etherscan.io/tx/0x3a4ee90cf343e031bee838a97a3a44f4421d1a78168f4865c752ee8db0511b02) | Mayan Swift | 14.7962 ETH |
| 12:33:47 | [`0x5124bad4…57a3`](https://etherscan.io/tx/0x5124bad420815cc40f11750a7f4e7cdc94024606fcb85d28373a87c4564757a3) | Mayan Swift | 14.7962 ETH |
| 12:36:35 | [`0x7a6fb4b2…6535c`](https://etherscan.io/tx/0x7a6fb4b2a7376b7631d5ea327373c394a61d7b6be89417172b3dcd7ba5c6535c) | unidentified solver (`Sweeper` contract) | 94.6360 ETH |
| 12:39:11 | [`0xaf1a75de…49907`](https://etherscan.io/tx/0xaf1a75deea2e847317863aa3afbe38d6a0f76902e3ef621f4cd8357869149907) | unidentified (EOA `0x2cff…2680`) | 2.0801 ETH |
| | | **Total** | **1,111.2630 ETH** |

Across delivered 807.21 ETH, Mayan 207.34 ETH, and two unidentified sources 96.72 ETH (8.7%). The last two arrived within 20 minutes of the others and complete the round total. Their bridge could not be confirmed through the Across, Mayan, Relay or deBridge APIs.

At 12:52 the attacker sent a 1 ETH test and then 1,110.2631 ETH to `0xfc3bbf34cb8789ca029db252e0dc1ccad6bdecab`. **The funds then sat untouched for 12 days.** On 20 October at 02:44:59 they moved in one transfer of 1,111.2631 ETH to `0x721debf85a1bcc61dcb455d100ff69a474db6865` ([`0x9a65b28b…40c0`](https://etherscan.io/tx/0x9a65b28bfdf62383fcb725d73a0431bc5d69a4f18611218b7387460d0d8840c0)).

![ChainRecon flow graph: 0x049b…7e80 → 0xfc3b…ecab → 0x721d…6865 → Tornado Cash router](images/01-eth-theft-to-tornado.png)
*Figure 1. ChainRecon auto trace from the theft address on Ethereum (depth 4). The trace stops at the Tornado Cash router, labelled as a mixer (risk 90/100).*

### 5.3 Ethereum: Tornado Cash

Between 02:45 and 03:04 on 20 October, `0x721d…6865` made 15 deposits through the Tornado Cash router `0xd90e2f925da726b50c4ed8d0fb90ad053324f31b`. Withdrawals to the three addresses in the alert started 2 h 40 min later and went through two relayers (`0x213cfeb8…76ef`, `0xda0b76cc…f753`).

**Table 3. Tornado Cash notes in and out**

| Pool | Deposited by `0x721d…6865` (02:45–03:04) | Withdrawn to `0xb8b2…9d2b` | to `0x8e4a…e848` | to `0x35c7…0bfe` | Withdrawn total |
|---|---|---|---|---|---|
| 100 ETH | 11 | 3 | 4 | 4 | 11 |
| 10 ETH | 1 | – | 1 | – | 1 |
| 1 ETH | 1 | – | – | 1 | 1 |
| 0.1 ETH | 2 | – | 1 | – | 1 |
| **ETH** | **1,111.2** | 300 | 410.1 | 401 | **1,111.1** |
| Time | | 05:43–05:59 | 06:10–06:38 | 06:40–06:50 | |

ChainRecon's Tornado module (`chainrecon tornado link`) scores each withdrawal separately. It rates each pairing **low** and ranks `0x721d…6865`'s deposits by time order. That is correct for a single 100 ETH note: about 480 deposits went into the same pool in the preceding 30 days. The case rests on the **set** of notes instead. A depositor and a group of withdrawers that use exactly 11 × 100, 1 × 10, 1 × 1 and 1 × 0.1 ETH within four hours, with nothing else, is a strong match. The fund flow on the other side of the bridge (section 5.4) points to the same people. One 0.1 ETH note was not withdrawn to these addresses.

![ChainRecon Transfers tab for 0x8e4a…e848: Tornado Cash withdrawals in, swaps and USDT0 sends out](images/02-eth-withdrawal-transfers.png)
*Figure 2. Transfers of withdrawal address `0x8e4a…e848`. Incoming rows are tagged as Tornado Cash pools. Outgoing rows show the swap to USDT (`0x2361…de85`), the USDT approval (`0xdac1…1ec7`) and the bridge fee paid to `0x1f74…dfb0` (USDT0).*

### 5.4 Ethereum → Tron: swaps and the USDT0 bridge

Each withdrawal address repeated the same three-step pattern within minutes of every 100 ETH it received:

1. Swap ETH → USDT through `0x23617e59a5925b2a4bf75d73ff6711cd0b29de85` (verified contract `UniversalRouter`). One swap used CoW Swap's ETH Flow contract `0xba3cb449…eadec`.
2. Approve USDT.
3. Call `send(...)` on `0x1f748c76de468e9d11bd340fa9d5cbadf315dfb0`, the verified `UsdtOFT` contract of the USDT0 Legacy Mesh, which moves USDT between Ethereum and Tron over LayerZero.

The `send` call carries the destination in its calldata: `dstEid` and a 32-byte recipient. Every call has `dstEid = 30420` (Tron), and the recipient decodes to a Tron address. **The Ethereum → Tron link is therefore read from the transaction itself, not inferred from timing.**

**Table 4. USDT0 bridge sends (Ethereum) and their Tron recipients**

| Time (UTC) | From | Ethereum transaction | USDT sent | Tron recipient (decoded) |
|---|---|---|---|---|
| 05:48:23 | `0xb8b2…9d2b` | [`0xe1483b9c…4e4c`](https://etherscan.io/tx/0xe1483b9c35511b4b7c1076d4dfc2cb40cfbb78f678f43672ebd49b0026d94e4c) | 238,033.62 | `TZ3H7Z4vFrpr6Rcnq1wRT3j8PDhJPHpzyS` |
| 05:58:11 | `0xb8b2…9d2b` | [`0x65b37580…19fb`](https://etherscan.io/tx/0x65b375804d40fbfbc7fa3ed1f15457cc3ef5fbeaa1ce02ec8dac147b6e8f19fb) | 237,810.87 | `TZ3H7Z…pzyS` |
| 06:06:47 | `0xb8b2…9d2b` | [`0x68c2e839…8904`](https://etherscan.io/tx/0x68c2e83973fe45f358068c6bccb1e4a780efc3cf37be249fd7a377a1fe1d8904) | 238,586.55 | `TZ3H7Z…pzyS` |
| 06:15:47 | `0x8e4a…e848` | [`0xdf25600f…312e`](https://etherscan.io/tx/0xdf25600fdb6e5317b7003f11d4fb940f29e2f0f5f1950b19a79e78990ae8312e) | 237,029.06 | `THqY7jxjxU1SdHqhNHKHn5m5mm3gSnQTAP` |
| 06:27:11 | `0x8e4a…e848` | [`0x59e2e0e4…13b1`](https://etherscan.io/tx/0x59e2e0e433e5fb1425db274577c95c96702938f480d566156e7fea3c2b4313b1) | 474,128.33 | `THqY7j…QTAP` |
| 06:41:23 | `0x8e4a…e848` | [`0x1708c5df…8f03`](https://etherscan.io/tx/0x1708c5df115d1338d390014b33bdd217aea468ec87360a46899561f5e4bb8f03) | 261,366.13 | `THqY7j…QTAP` |
| 06:54:11 | `0x35c7…0bfe` | [`0x6571257d…3f3a`](https://etherscan.io/tx/0x6571257d725986bbd46a7933f3cbadeee15e170ee8d56d6c888ec55fecae3f3a) | 951,134.87 | `TLgY7igNZhd3kLu44YPxHevhZKwTUFoja2` |
| | | | **2,638,089.42** | |

The first bridge send left Ethereum 5 minutes after the first Tornado withdrawal. The last one left 4 minutes after the last withdrawal.

### 5.5 Tron: consolidation and 1,000,000 USDT tranches

The three Tron recipients forwarded everything to the two consolidation addresses in the alert.

**Table 5. Into the consolidation addresses (Tron, 20 October)**

| Time (UTC) | From | To | Tron transaction | USDT |
|---|---|---|---|---|
| 06:11:42 | `TZ3H7Z…pzyS` | `TEvUsn…8TBU` | [`5d5fbf2a…2820`](https://tronscan.org/#/transaction/5d5fbf2a9a113a7dd53313387788fafa599118a435b5917ba2da4efb3a682820) | 714,213.71 |
| 06:33:03 | `THqY7j…QTAP` | `TEvUsn…8TBU` | [`cb8a73a2…3e49`](https://tronscan.org/#/transaction/cb8a73a2ffbb7c609e1c2a7ebdbaf03a09e2a4d305a4c7329048f6dc2cc23e49) | 468,655.63 |
| 07:06:15 | `TLgY7i…oja2` | `TVxzjn…Voux` | [`8fa2ec8b…3f2d71`](https://tronscan.org/#/transaction/8fa2ec8b03363f2bb08bfea250e3a4b23746b8db6dde9cba74af582ab63f2d71) | 950,846.53 |
| 07:06:30 | `THqY7j…QTAP` | `TVxzjn…Voux` | [`98ec979d…a408`](https://tronscan.org/#/transaction/98ec979dd9914679d4ba6ce7d7fe5e06ca8f21c2de6c3ae4e8cd68dd9b07a408) | 49,153.47 |
| 07:07:30 | `THqY7j…QTAP` | `TEvUsn…8TBU` | [`5d4cb110…bc1f`](https://tronscan.org/#/transaction/5d4cb110a812bd8e7014419e1900bf94c61409d922e054199976f3613ea3bc1f) | 454,416.66 |
| | | | | **2,637,286.00** |

`THqY7j…QTAP` split its funds so that `TVxzjn…Voux` received exactly **1,000,000.00** USDT from this theft (950,846.53 + 49,153.47).

The consolidation addresses were not used for this theft alone. Each one took in about **5.0M USDT** from five senders within 1 h 50 min and sent out exactly five transfers of **1,000,000 USDT**. The other inflows came through `TLQeYsCQQPUBrrmMP3GFu4R9uxfNWs34GK` and `TY1PCnLGVpG3ao5wEiYkicyQAMbQgXQFWj`, which were funded from high-volume service wallets. The alert's graph groups those senders into a DPRK-attributed cluster. ChainRecon flags both consolidation addresses with a *gather-scatter* pattern (5 senders, then 6 recipients in 1 hour).

**Exact allocation.** Each outgoing 1,000,000 USDT transfer was preceded by inflows that add up to exactly 1,000,000 USDT since the previous one (the 10 USDT tests aside). Matching inflows to tranches gives the destination of every part of this theft:

**Table 6. Outgoing tranches that contain funds from this theft**

| Time (UTC) | From | To | Tron transaction | Tranche | Of which from this theft |
|---|---|---|---|---|---|
| 06:13:33 | `TEvUsn…8TBU` | `TBTCwB4htTsk3VuDztSVpNHCv9odvKB12B` | [`9b239cc8…18bc`](https://tronscan.org/#/transaction/9b239cc88cfcc6993d4cf15e331e65497f7425282b44a33419268f3f3f3d18bc) | 1,000,000 | 714,213.71 |
| 06:34:00 | `TEvUsn…8TBU` | `TNfun2KQ1pWwkHAefn12osqn7HMH9PR6es` | [`d773fd4f…1797`](https://tronscan.org/#/transaction/d773fd4f821536bfc069cd98eb9cbe5b394cf9a7aec198e7dbf6812e3fce1797) | 1,000,000 | 468,655.63 |
| 07:08:00 | `TVxzjn…Voux` | `TE7ZPHcCC8E7MUAbTpwhMgRuzhVoJPpe7i` | [`456af159…110b`](https://tronscan.org/#/transaction/456af1593ecdfea9c2001123d198f114ed13dc1b124665a73b51898b1bcc110b) | 1,000,000 | 1,000,000.00 |
| 07:09:09 | `TEvUsn…8TBU` | `TH6fn8NtTB9QpXN8kJraAN4BDwrEasVYpL` | [`062d7c38…0756`](https://tronscan.org/#/transaction/062d7c38347173374111b2b905eec61d41c953a6fbeed27fb980b6db48970756) | 1,000,000 | 454,416.66 |
| | | | | | **2,637,286.00** |

The ten recipients of the 1,000,000 USDT tranches had each received a **10 USDT test transfer** between 05:25 and 05:29, before any large inflow arrived. A recipient list prepared and tested in advance fits a pre-arranged OTC settlement. The alert describes the recipients as Chinese OTC desks. From there the funds moved on in round amounts, for example `TH6fn8…VYpL` → 1,000,000 USDT to `TUer62…CoCKx`.

![ChainRecon flow graph on Tron from THqY7j…QTAP: both consolidation addresses and the 1,000,000 USDT tranches](images/03-tron-consolidation-to-otc.png)
*Figure 3. ChainRecon auto trace on Tron (USDT, depth 3) from the bridge recipient `THqY7j…QTAP`. It reaches both consolidation addresses and the tranches of 1,000,010 USDT (1M plus the 10 USDT test) to the next addresses.*

![ChainRecon timeline for TEvUsn…8TBU: 19 of 24 transfers in 1.2 hours](images/04-tron-timeline.png)
*Figure 4. Timeline of `TEvUsn…8TBU`: 19 of 24 USDT transfers fall within 1.2 hours. Its whole life is 5,000,100 USDT in and the same out on a single morning.*

**Other operational details on Tron:**

- `TVJpKYRdQjsU27du6XnihokLzaR5jPsK6L` sent the first TRX to both consolidation addresses and collected the leftovers from `TVxzjn…Voux` at 07:15. It is a common controller.
- Every USDT transfer was preceded by a 4.746 TRX payment to `TZ5VUwCDAUrF2Bp573R1u89SQ4bj5nk7Kw`, consistent with an energy-rental service.
- **Freeze status:** `chainrecon freeze` finds no USDT at either consolidation address. The window for a Tether freeze at this hop closed on the same morning.

### 5.6 Address poisoning aimed at the launderer

ChainRecon's poisoning check on `0x049b…7e80` finds four look-alike addresses that imitate the attacker's own next hop `0xfc3bbf34…bdecab`. They planted zero-value transfers and fake "ETH" tokens in its history, one with a look-alike symbol (`Е⁯ΤН⁯`, built from Cyrillic and Greek letters and invisible characters), from 12:53 on 8 October, one minute after the real transfer. The same happened on Tron: within seconds of each 10 USDT test, dust from vanity addresses ending in `…q3B` and `…rw` imitated the recipients `TXBQuu…Kq3B` and `TRCJDf…F7rw`. Poisoning bots evidently watch large flows, whoever owns them.

![ChainRecon poisoning check on 0x049b…7e80: four look-alikes of 0xfc3bbf34…bdecab](images/05-eth-poisoning.png)
*Figure 5. Poisoning check on the theft address: four strong look-alikes of its real counterparty.*

---

## 6. Conclusions

1. **The route is confirmed end to end.** Bridge records tie BSC to Ethereum (Across, Mayan), and calldata ties Ethereum to Tron (USDT0). Only the Tornado Cash step is inferential, and the note set matches exactly.
2. **The laundering was planned.** The attacker waited 12 days, then went from the first Tornado deposit to the last OTC tranche in 4 h 24 min, with recipients tested before the money arrived.
3. **This theft was mixed into a larger 10M USDT settlement.** The consolidation addresses batched it with about 7.36M USDT from other sources into ten 1,000,000 USDT tranches. Exact allocation shows this theft's 2,637,286 USDT went to four of the ten recipients: `TBTCwB…B12B`, `TNfun2…R6es`, `TE7ZPH…pe7i` and `TH6fn8…VYpL`.
4. **Recovery prospects are poor on-chain.** No USDT remains at the consolidation addresses. Further action depends on the OTC desks behind the tranche recipients and on law-enforcement requests to Tether and to any exchange those funds reach.

## 7. Limits of this report

- **BSC history.** Free API access does not cover BSC history, so ChainRecon could not read the victim's transfers itself. The theft amount comes from the public alert. The BSC deposits in Table 1 were read from transaction receipts and bridge APIs.
- **Tornado Cash.** No method links a Tornado deposit to a withdrawal with certainty. The note-set match is strong circumstantial evidence, not proof.
- **USDT0 decoding was manual.** ChainRecon's bridge heuristic follows the same address across chains, which fails between `0x…` and `T…` addresses. I decoded the OFT `send` calls separately. Adding this decoder to the tool is a planned improvement.
- **Attribution.** "SquidSquad", "DPRK" and "Chinese OTC" are claims from the public alert. ChainRecon has no label for any address in this case apart from bridges and Tornado Cash.
- Two Ethereum inflows (96.72 ETH, 8.7%) came from a solver this report could not identify.

## 8. How to reproduce

With [ChainRecon](https://github.com/OpSecSpider/ChainRecon) installed and a free Etherscan key:

```bash
chainrecon trace 0x049b1ecce5e2fb254821bc9dc3ae98c5a6eb7e80 --chain eth --depth 4          # Figure 1
chainrecon tornado link 0x8e4a232ac8a05d1f4cfe4458a96a581ceeb7e848                          # section 5.3
chainrecon trace THqY7jxjxU1SdHqhNHKHn5m5mm3gSnQTAP --chain tron --asset usdt --depth 3     # Figure 3
chainrecon freeze TEvUsnwXvprdvB7eNGiqh6rDiMqFiC8TBU --chain tron                           # section 5.5
chainrecon serve                                                                           # web UI for Figures 1–5
```

The bridge links were checked with the Across API (`/api/deposit/status`), the Mayan explorer API and by decoding the `fillRelay` and OFT `send` calldata.

## 9. Appendix: addresses

| Role | Chain | Address |
|---|---|---|
| Victim | BSC | `0x579be84d2a0f7bcfc34b4b3883153adec84ff153` |
| Theft address | BSC, Ethereum | `0x049b1ecce5e2fb254821bc9dc3ae98c5a6eb7e80` |
| Hop 1 (12 days dormant) | Ethereum | `0xfc3bbf34cb8789ca029db252e0dc1ccad6bdecab` |
| Tornado depositor | Ethereum | `0x721debf85a1bcc61dcb455d100ff69a474db6865` |
| Tornado withdrawal | Ethereum | `0xb8b25f535a6e51d0b18c48941d791c7e83559d2b` |
| Tornado withdrawal | Ethereum | `0x8e4a232ac8a05d1f4cfe4458a96a581ceeb7e848` |
| Tornado withdrawal | Ethereum | `0x35c72e26f6888b4cba8668c6cfa4143599680bfe` |
| USDT0 recipient | Tron | `TZ3H7Z4vFrpr6Rcnq1wRT3j8PDhJPHpzyS` |
| USDT0 recipient | Tron | `THqY7jxjxU1SdHqhNHKHn5m5mm3gSnQTAP` |
| USDT0 recipient | Tron | `TLgY7igNZhd3kLu44YPxHevhZKwTUFoja2` |
| Consolidation | Tron | `TEvUsnwXvprdvB7eNGiqh6rDiMqFiC8TBU` |
| Consolidation | Tron | `TVxzjnx3GPDTciiuagXPaUbU5f5y13Voux` |
| Common funder | Tron | `TVJpKYRdQjsU27du6XnihokLzaR5jPsK6L` |
| Tranche recipient (this theft) | Tron | `TBTCwB4htTsk3VuDztSVpNHCv9odvKB12B` |
| Tranche recipient (this theft) | Tron | `TNfun2KQ1pWwkHAefn12osqn7HMH9PR6es` |
| Tranche recipient (this theft) | Tron | `TE7ZPHcCC8E7MUAbTpwhMgRuzhVoJPpe7i` |
| Tranche recipient (this theft) | Tron | `TH6fn8NtTB9QpXN8kJraAN4BDwrEasVYpL` |
| Tranche recipient (other funds) | Tron | `TXBQuusyouYXnrQrRkmM6AsSTpXaBHKq3B`, `TRCJDfpP8bguiuicepvakdSJXazhyXF7rw`, `TPDFv52cGP9tPPsrS8Ms8Y74qLt2kPW7Uf`, `TRCTJYHV8ze29JW1WnGyjUsWDycSP2i3HV`, `TESsJ9zVXGNAKpP7KKqFmHAMTmjrdsPL49`, `TXQRU9wFy5bu2Ead7YF1QdnK6N9XiAiS5W` |

Full transaction lists are in [`data/`](data).

---

*Report by OpSecSpider. Screenshots are from ChainRecon. Contact via GitHub.*
