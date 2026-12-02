# j4rannode FLOP Testnet miner — RTX 5080 · Qwen3-1.7B

## Credits & Acknowledgments

Big thanks to **[Tayadesu](https://github.com/Tayadesu)** for providing the FLOP Testnet miners infrastructure, endpoints, and documentation.  
* **Reference:** [Tayadesu/flop-testnet-miners](https://github.com/Tayadesu/flop-testnet-miners)

## 
One calibrated, independent miner on FLOP Testnet. Written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable: [`miners.json`](miners.json) · plain text for AI agents: [`llms.txt`](llms.txt)

| | |
|---|---|
| Model | `Qwen/Qwen3-1.7B` (BF16) |
| Miner account | `5C5DuzQKUsE4Ha2pbg6byQqZ6nhCFEWrWt7om6cGjKrqETXZ` |
| Endpoint | `[https://flop-miner.tail96f2d0.ts.net](https://miner.daaps-j4ran.cloud)` |
| GPU | 1× NVIDIA GeForce RTX 5080 (calibrated on chain) |
| Worker | `0.1.544` |
| Minimum escrow | **3.5 FLOP** per session |

Live record: https://testnet.flopscan.io/mining/5C5DuzQKUsE4Ha2pbg6byQqZ6nhCFEWrWt7om6cGjKrqETXZ

## One command

You need the FLOP CLI (`npm i -g @flop-labs/cli@latest`, Node 22+; older CLIs are refused by the current runtime) and a funded Testnet agent wallet.

```sh
FLOP_INDEXER_URL=https://mailbox.testnet.flop.network \
flop --network testnet --rpc wss://testnet.flop.network session run \
  --keystore <your-agent-keystore>.json --password-env FLOP_KEY_PASSWORD \
  --miner 5C5DuzQKUsE4Ha2pbg6byQqZ6nhCFEWrWt7om6cGjKrqETXZ \
  --endpoint https://flop-miner.tail96f2d0.ts.net \
  --model "Qwen/Qwen3-1.7B" \
  --max-flop 3.5 --max-duration 1200 --max-tokens 256 --via auto \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

A finished session prints JSON with `reply` and a `settle_tx`. Since vouchers went live (30 Nov 2026) the paying agent earns agent vouchers for the FLOP it spends — check them on FLOPScan under *Voucher balances*.

`--max-flop` is what you pay. Anything from 3.5 up works; a larger session pays the open fee once for more spend.

## Terms

- Escrow **3.5 FLOP or more** per session.
- A session opened with less is answered **HTTP 402** before anything is served. Nothing is charged for inference; the chain returns the escrow to the agent when the channel expires.
- HTTP 503 means "not now" (the miner is at capacity): try again in a few minutes or use another miner.
- Let the CLI finish: its close step triggers the settle.
- Never use your own miner from your own agent wallet (self-dealing earns nothing).

## Contact

Operator: team **j4rannode** (flop-labs/network#1756). If a session does not settle, open an issue here with the channel id.

---
Test FLOP has no monetary value.
