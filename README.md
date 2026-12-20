# Solana Execution Lab

I’m an independent developer building and operating a trading system on Solana. I write the execution engine in Rust and use Python and JavaScript for monitoring, replay, and a browser-based control panel.

This project has been developed and operated privately. I recently created this public repository to share an overview of my engineering work while keeping the proprietary implementation confidential.

One question drives much of my work. **When a transaction misses its intended slot, where did the time go?** I record local scheduling, transport activity, provider responses, and on-chain outcomes separately so I can follow an attempt across those stages.

## How I trace a trade

| Stage | What I check |
| --- | --- |
| Observe | Match early events to the pool and transaction signature, then check them against subsequent chain data. |
| Prepare | Build and sign the transaction, record the attempt, and check wallet availability and risk limits. |
| Dispatch | Measure queueing, the final checks before submission, and the first call into the HTTP transport. |
| Verify | Compare provider acknowledgements with transaction status and block position when available. |
| Reconcile | Resolve uncertain submissions and check balances before releasing the wallet for reuse. |

## A sample from the execution engine

![Local buy dispatch in microseconds. Median, p95 and p99 for lock wait were 5, 423 and 2254. Lock hold was 77, 303 and 1831. First transport poll was 113, 354 and 3158.](assets/dispatch.png)

The median wait for the dispatch lock was just **5 µs**, yet at the 99th percentile it reached **2.254 ms**. That gap is why I look at the slowest attempts alongside the median. A short typical wait can hide delays that matter when many transactions become ready together.

<details>
<summary>Measurement method and limits</summary>

I used recorded Raydium CPMM buy attempts admitted between 00:00 and 12:00 UTC on 20 December 2026. The sample covers 1,705 distinct transaction signatures across eight submission routes. It excludes attempts rejected before admission.

The values are nearest-rank percentiles of elapsed wall time, including time when a thread may have been descheduled. The first transport poll measures time spent in the initial call to the asynchronous transport. The call may return while work is still pending. These measurements establish neither network delivery nor block inclusion. Each row has its own distribution, so the percentiles cannot be added to estimate total latency.

</details>

## Current research

I’m studying how transaction ordering affects execution quality when trading assets I already hold. My next step is to compare the intended order of transactions with their actual positions in a block. The sample above covers the buy engine only.

This repository contains a public engineering overview. The implementation, trading parameters, and raw transaction logs remain private.
