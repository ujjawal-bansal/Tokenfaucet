# TokenFaucet

A Stellar Testnet faucet built with Rust, Soroban and React. A wallet can claim again after **17,280 ledgers**. At five seconds per ledger that is about 24 hours. The contract checks the ledger sequence, so the countdown is an estimate.

[Frontend](https://tokenfaucet.vercel.app) · [Faucet contract](https://stellar.expert/explorer/testnet/contract/CCD2K3I3NSQ25QRFXISDEWAIQM4LJUIRQXAFFVSMJWATRI7T6KCPCUJ2) · [Token contract](https://stellar.expert/explorer/testnet/contract/CD42T52V7UI2WZOGIH4LHNTX3YA642RJU4E43IXQYNH2UUAQ6SC2JZ2X)

## Run the frontend

Use Node.js, npm and a Freighter wallet configured for Testnet. From the repository root, install the frontend dependencies.

```bash
cd frontend
npm install
```

Create `frontend/.env.local` with the public IDs of a funded, initialized deployment. These are the Testnet IDs linked above. Replace both if the deployment is no longer available.

```dotenv
VITE_CONTRACT_ID=CCD2K3I3NSQ25QRFXISDEWAIQM4LJUIRQXAFFVSMJWATRI7T6KCPCUJ2
VITE_TOKEN_ID=CD42T52V7UI2WZOGIH4LHNTX3YA642RJU4E43IXQYNH2UUAQ6SC2JZ2X
```

Run `npm run dev` in `frontend/`. [The Stellar client](frontend/src/lib/stellar.js) defaults to Testnet and accepts `VITE_NETWORK_PASSPHRASE` and `VITE_SOROBAN_RPC_URL` overrides. Restart Vite after changes. Use `npm run build` to produce the frontend bundle.

## How a claim works

1. An administrator calls `initialize(admin, token, token_name, drip_amount)` once and ensures the faucet holds enough tokens. Amounts are in token base units. The administrator can change the amount with `set_drip(admin, new_amount)`.
2. Freighter signs a claim for the connected address. [The contract](contract/src/lib.rs) checks the caller's authorization and the ledger gap since the last successful claim.
3. A successful transfer updates the address's claim record and the faucet totals. `cooldown_remaining(claimer)` returns a ledger count. Zero means the cooldown has elapsed, even if the faucet lacks funds.

Use `get_config()`, `get_claim_record(claimer)` and `faucet_balance()` to inspect state.

## Deploying a separate test instance

Review [scripts/deploy.sh](scripts/deploy.sh) before running it from the repository root. It uses the Stellar CLI, Rust/Cargo with the `wasm32-unknown-unknown` target and `grep -P`. It creates or reuses CLI identities, submits Testnet transactions and writes `frontend/.env`. Check for conflicting values in `.env.local`. Verify the faucet balance and claim record separately because the script tolerates some failed commands.

The [deployment workflow](.github/workflows/deploy.yml) listens for pushes to `main`. The repository's default branch is `master`.
