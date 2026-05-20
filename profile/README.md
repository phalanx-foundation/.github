<div align="center">

<img src="https://raw.githubusercontent.com/phalanx-foundation/plx-token/master/metadata/logo.png" width="160" alt="Phalanx Foundation" />

# Phalanx Foundation

**Open-source primitives for the TON ecosystem.**

[![TON](https://img.shields.io/badge/Built%20on-TON-0098EA?style=flat-square)](https://ton.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://github.com/phalanx-foundation/plx-token/blob/master/LICENSE)
[![Tests](https://img.shields.io/badge/tests-60%2F60%20passing-brightgreen?style=flat-square)](https://github.com/phalanx-foundation/plx-token/tree/master/tests)

</div>

---

## About

Phalanx Foundation builds **open-source smart-contract infrastructure** for the
[TON blockchain](https://ton.org). Our focus is on production-grade primitives
that follow established standards (TEP-74, TEP-89), pair clean technical design
with full on-chain transparency, and ship with comprehensive test coverage.

We believe sound public infrastructure is built in the open. Every line of our
code, every contract address, every treasury policy is public and verifiable —
no NDAs, no closed audits, no insider deals.

---

## Active Projects

### Phalanx (PLX)

Our flagship: a TEP-74 standard utility jetton on TON with on-chain linear
vesting for the team allocation.

| Property | Value |
| ---: | :--- |
| **Token** | Phalanx |
| **Symbol** | PLX |
| **Decimals** | 9 |
| **Total Supply** | 1,000,000,000 PLX (fixed after admin renounce) |
| **Standard** | TEP-74 jetton · TEP-89 metadata |
| **Vesting** | 6-month linear · 100M PLX · enforced by smart contract |
| **Test coverage** | 60+ unit tests, all passing |
| **Status** | ✅ Live on TON testnet · mainnet pending |

**Repository →** [`phalanx-foundation/plx-token`](https://github.com/phalanx-foundation/plx-token)

| Where to look | What's there |
| :--- | :--- |
| [`contracts/`](https://github.com/phalanx-foundation/plx-token/tree/master/contracts) | Tolk source for `JettonMinter`, `JettonWallet`, `TeamVesting` |
| [`tests/`](https://github.com/phalanx-foundation/plx-token/tree/master/tests) | 60+ unit tests across admin, gas, protocol, vesting, wallet behavior |
| [`docs/TOKENOMICS.md`](https://github.com/phalanx-foundation/plx-token/blob/master/docs/TOKENOMICS.md) | Distribution, vesting schedule, treasury policy |
| [`docs/TRANSPARENCY.md`](https://github.com/phalanx-foundation/plx-token/blob/master/docs/TRANSPARENCY.md) | Public wallet registry & movement policy |
| [`docs/ARCHITECTURE.md`](https://github.com/phalanx-foundation/plx-token/blob/master/docs/ARCHITECTURE.md) | Contract design & message flows |
| [`docs/TESTNET-DEPLOYMENT-RECORD.md`](https://github.com/phalanx-foundation/plx-token/blob/master/docs/TESTNET-DEPLOYMENT-RECORD.md) | Live testnet evidence with explorer links |
| [`docs/MAINNET-CHECKLIST.md`](https://github.com/phalanx-foundation/plx-token/blob/master/docs/MAINNET-CHECKLIST.md) | Production deploy gates |
| [`CONTRIBUTING.md`](https://github.com/phalanx-foundation/plx-token/blob/master/CONTRIBUTING.md) | Setup, PR checklist, style |
| [`SECURITY.md`](https://github.com/phalanx-foundation/plx-token/blob/master/SECURITY.md) | Responsible-disclosure policy |

---

## Operating Principles

1. **Open source by default.** Every contract we deploy is reproducible from
   public source. Anyone can compile and verify the cell hashes against
   on-chain bytecode.
2. **No private sale · no presale · no insider mints.** Initial distribution
   is documented in the public wallet registry. There is no undocumented
   allocation.
3. **Smart-contract enforced commitments.** The team allocation is locked by
   the vesting contract, not by promises. The beneficiary cannot withdraw more
   than the linearly-vested amount, no exceptions.
4. **Transparent operations.** Treasury moves, marketing spend, and admin
   operations are pre-announced and visible on-chain.
5. **Renounce admin once stable.** The mint admin will be permanently set to
   `addr_none` after a 7-day post-launch stabilization window — making the
   total supply mathematically fixed forever.

---

## Verify Anything You Read

For any claim about Phalanx — supply, distribution, vesting timer, admin
authority — you can verify on-chain without trusting us:

```bash
git clone https://github.com/phalanx-foundation/plx-token.git
cd plx-token
acton build && acton test                     # 60+ tests should pass
acton script scripts/info.tolk --net testnet  # live minter info
```

**Live testnet contracts:**

| Contract | Address | Explorer |
| :--- | :--- | :--- |
| Jetton Minter | `kQAslxaUshiiqy5FrTbYHbBpjBgmcyTHB8vKKCemFKp508xV` | [Tonviewer](https://testnet.tonviewer.com/kQAslxaUshiiqy5FrTbYHbBpjBgmcyTHB8vKKCemFKp508xV) |
| Team Vesting | `kQDNPoiPbKXwjt4i9SqtBmvbUlMgWz1jCR7M5Uwjj5fI8t1l` | [Tonviewer](https://testnet.tonviewer.com/kQDNPoiPbKXwjt4i9SqtBmvbUlMgWz1jCR7M5Uwjj5fI8t1l) |

---

## Get Involved

- **Issues / discussion:** [open an issue](https://github.com/phalanx-foundation/plx-token/issues)
- **Security disclosure:** see [SECURITY.md](https://github.com/phalanx-foundation/plx-token/blob/master/SECURITY.md)
- **Contributing:** see [CONTRIBUTING.md](https://github.com/phalanx-foundation/plx-token/blob/master/CONTRIBUTING.md)

---

<sub>*Phalanx Foundation · 2026 · MIT License · Built with [Acton](https://ton-blockchain.github.io/acton/) on [TON](https://ton.org)*</sub>
