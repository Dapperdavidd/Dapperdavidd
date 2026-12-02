<div align="center">

# Dapper 👾

### Blockchain Software Engineer · Rust backends · Payments & settlement

Ledgers that reconcile. Payouts that refund exactly once. Systems that hold up beyond the demo.

<br>

[![X](https://img.shields.io/badge/@Dapperdavidd__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Dapperdavidd_)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/david-adesanya-a9a553323)
[![Email](https://img.shields.io/badge/Say_Hello-000000?style=for-the-badge&logo=gmail&logoColor=white)](mailto:davidadesanya98@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://dapperdavidd-dap3.vercel.app/)

</div>

<br>

I build the parts of financial and on-chain products that move money: **Rust services, smart contracts, and the settlement logic between them**. I also study Accounting at the University of Lagos, which is a big part of why I care about ledgers that actually add up.

## Shipped to mainnet

<table>
<tr>
<td width="100%">
<sub>LIVE ON NEAR MAINNET / RUST SMART CONTRACT</sub>
<h2><a href="https://fliq.cash">Fliq ↗</a></h2>
<p><strong>Stablecoins in, local money out.</strong></p>
<p>Fliq turns USDC on NEAR into bank and mobile money payouts. I wrote the vault contract (<code>fliq-vault.near</code>) that holds user funds until a payout succeeds.</p>
<p><strong>What I built</strong><br>On-chain balance ledger · per-order payout reservations · release on failure · one-time refunds against a verified refund transaction · deposits restricted to Circle's native USDC</p>
<p><strong>Proof</strong><br>The first mainnet cash-out reached a Nigerian bank account about 40 seconds after Face ID. Reproducible contract builds, contract tests gated in CI, testnet acceptance run, and the mainnet deployment.</p>
<p><code>Rust</code> <code>near-sdk</code> <code>NEAR</code> <code>USDC</code> <code>CI/CD</code></p>
<p><a href="https://fliq.cash"><strong>Live app →</strong></a> &nbsp;·&nbsp; <a href="https://nearblocks.io/address/fliq-vault.near"><strong>Contract on NEAR →</strong></a></p>
</td>
</tr>
</table>

## Selected work

<table>
<tr>
<td width="100%">
<sub>SOLANA / PERPETUAL FUTURES</sub>
<h3><a href="https://github.com/Dapperdavidd/parallel">Parallel ↗</a></h3>
<p><strong>Trade emerging-market currencies at the rate people actually use.</strong></p>
<p>Perpetual futures on 13 currencies (NGN, KES, GHS, ZAR, BRL, INR and more), priced at the street rate instead of the official bank rate.</p>
<p><strong>Built:</strong> an open street-rate index from exchange order books and P2P desks that drops sources more than 3% off the median and pauses a market instead of quoting with fewer than two live sources, a keeper that pushes readings on-chain, markets and vaults on the Percolator perps engine, and the Next.js trading app.</p>
<p><strong>Status:</strong> live on Solana devnet with test USDC. Lint, typecheck, tests, and API smoke tests in CI.</p>
<p><code>TypeScript</code> <code>Solana</code> <code>Percolator</code> <code>Next.js</code> <code>Supabase</code></p>
<p><a href="https://parallel-navy.vercel.app"><strong>Live demo →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/Dapperdavidd/parallel"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/Dapperdavidd/parallel/tree/main/docs"><strong>Docs →</strong></a></p>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
<sub>MONAD / CROSS-BORDER PAYMENTS</sub>
<h3><a href="https://github.com/Dapperdavidd/ferry">Ferry ↗</a></h3>
<p>Cross-border dollars from your phone. Passkeys instead of seed phrases, AUSD transfers without holding gas, and atomic cash-out settlement.</p>
<p><strong>Built:</strong> React Native client, NestJS/PostgreSQL payment API, gasless relayer, receipt reconciliation, recipient-bound escrow, and the Solidity settlement contracts.</p>
<p><code>React Native</code> <code>NestJS</code> <code>PostgreSQL</code> <code>Solidity</code></p>
<p><a href="https://github.com/Dapperdavidd/ferry"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/Dapperdavidd/ferry/blob/main/docs/specs/cross-border-ausd-design.md"><strong>System design →</strong></a></p>
</td>
<td width="50%" valign="top">
<sub>RUST / FULL PRODUCT, SOLE ENGINEER</sub>
<h3><a href="https://github.com/Dapperdavidd/Noma">NOMA ↗</a></h3>
<p>A Nigerian real-estate marketplace for sale, rent, and short-let listings across all 36 states and the FCT.</p>
<p><strong>Built:</strong> everything, from the PostgreSQL schema and Rust API to the React frontend. Full-text search with cursor pagination, verified agents, secure account flows, signed uploads, and an auditable moderation queue.</p>
<p><code>Rust</code> <code>Actix Web</code> <code>SQLx</code> <code>PostgreSQL</code> <code>React</code></p>
<p><a href="https://github.com/Dapperdavidd/Noma"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/Dapperdavidd/Noma/blob/main/docs/architecture.md"><strong>Architecture →</strong></a></p>
</td>
</tr>
</table>

### More builds

<table>
<tr>
<td width="50%" valign="top">
<sub>STELLAR / ZK SETTLEMENT</sub>
<h3><a href="https://github.com/Dapperdavidd/noir-rail">NoirRail ↗</a></h3>
<p>Shielded settlement for tokenized real-world assets on Stellar. Hidden amounts and positions, with verifiable disclosure for auditors.</p>
<p><code>Rust no_std</code> <code>Soroban</code> <code>Circom</code> <code>Groth16</code></p>
</td>
<td width="50%" valign="top">
<sub>X LAYER / AGENT PAYMENTS</sub>
<h3><a href="https://github.com/Dapperdavidd/metriq">Metriq ↗</a></h3>
<p>Spending caps for AI agents. A payment router that declines instead of reverting at the cap, so every cap-out stays on-chain as a receipt.</p>
<p><code>Solidity</code> <code>Foundry</code> <code>Noir</code> <code>Next.js</code></p>
</td>
</tr>
</table>

## Building in public

> ### [Rust to Mainnet ↗](https://github.com/Dapperdavidd/Rust-to-Mainnet)
>
> A free, open-source series that goes from your first line of code to Solana smart contracts: 160 articles across 9 stages, covering Rust, backend engineering, and blockchain. Stage 1 is in progress.
>
> ### [Wallet-API ↗](https://github.com/Dapperdavidd/Wallet-API)
>
> A wallet API I'm building from first principles while going deeper into production Rust.
>
> `Rust` · `Actix Web` · `SQLx` · `PostgreSQL`

## Stack

| Area | Tools |
| --- | --- |
| **Core** | Rust · Actix Web · Tokio · SQLx · PostgreSQL · TypeScript |
| **Blockchain** | NEAR · Solana · Solidity · Foundry · EVM (Base, Monad) · Stellar/Soroban · ZK (Circom, Groth16, Noir) |
| **Backend & infra** | REST · WebSockets · background jobs · auth/JWT · rate limiting · Docker · CI/CD · NestJS |
| **Frontend & mobile** | React · Next.js · Tailwind CSS · React Native |

<br>

<div align="center">

### “Good software should make invalid states difficult to represent.”

The rules should be explicit. The data should tell the truth. The system should survive contact with the real world.

<br>

[**X**](https://x.com/Dapperdavidd_) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/david-adesanya-a9a553323) &nbsp;·&nbsp; [**Email**](mailto:davidadesanya98@gmail.com) &nbsp;·&nbsp; [**Portfolio**](https://dapperdavidd-dap3.vercel.app/)

</div>
