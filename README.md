# LaunchForge — Solana Meme Coin Launchpad (starter)

A Next.js starter for a professional dark Solana token-launch website. The current build is intentionally **Devnet-only**.

## What this version does

- Connects a Phantom wallet.
- Lets a creator enter a token name, symbol, initial supply and decimals.
- Creates a basic SPL Token mint on Solana Devnet.
- Creates the creator's associated token account and mints the initial supply to it.
- Adds a fixed SOL launch-fee transfer to the **same atomic transaction** as token creation. If the transaction fails, the fee transfer does not settle.
- Shows the mint address and transaction links after confirmation.

## Important current limitations

- Name and symbol are form labels only in this first milestone. They are **not yet published as on-chain token metadata**. The next milestone should add Metaplex Token Metadata and an image/JSON upload flow (for example, through an IPFS pinning provider).
- This creates a token mint only. It does not create a bonding curve, liquidity pool, exchange listing, or guarantee that the token can be traded.
- The launch fee is an example default of `0.01 SOL`. Decide the real amount and disclose it clearly before launch.
- The creator pays Solana network fees and rent-exemption costs separately from the platform fee.
- There is no database, user account system, launch history indexer or admin panel yet.
- This has not been dependency-installed, typechecked, audited or tested against a live RPC in this environment. Run the checks below on your machine and test with Devnet SOL only.

## Requirements

- Node.js 20 LTS or newer
- npm
- Phantom browser wallet
- A little Devnet SOL for testing (get it from an official Solana Devnet faucet)

## Step 1 — Install

```bash
npm install
```

## Step 2 — Configure the fee wallet

Copy `.env.example` to `.env.local`:

```bash
# macOS / Linux
cp .env.example .env.local

# Windows PowerShell
Copy-Item .env.example .env.local
```

Edit `.env.local` and set a Solana **public address** that you control:

```env
NEXT_PUBLIC_TREASURY_WALLET=YOUR_PUBLIC_SOLANA_WALLET_ADDRESS
NEXT_PUBLIC_LAUNCH_FEE_SOL=0.01
```

The treasury address is public, so it is safe to place in this public environment variable. **Never put a private key, seed phrase or wallet export in this file or in the website.** For a real business, use a dedicated treasury wallet with strong access controls.

## Step 3 — Run locally

```bash
npm run dev
```

Open http://localhost:3000. In Phantom, switch the network to **Devnet**, connect the wallet, enter token details and test. Make sure the connected wallet has Devnet SOL. The default fee amount is also paid in Devnet SOL and goes to the configured treasury address.

## Step 4 — Check the project

```bash
npm run typecheck
npm run build
```

Resolve any package/API changes reported by the current installed Solana wallet-adapter versions before proceeding.

## Architecture

```text
Browser (Next.js)
  ├── Phantom wallet adapter
  ├── Token launch form and validation
  └── Transaction builder
        └── One Solana Devnet transaction
              ├── Transfer fixed launch fee → platform treasury
              ├── Create SPL mint account
              ├── Initialize mint
              ├── Create creator associated token account
              └── Mint initial supply → creator
```

No private key is held by the website. The user signs the transaction in Phantom. The mint keypair is generated temporarily in the browser and signs only the new mint-account creation.

## Before mainnet

1. Add on-chain token metadata and secure image/metadata upload.
2. Add server-side launch records and transaction verification; never trust a browser-only success message as accounting proof.
3. Add abuse controls, monitoring, rate limiting and operational recovery procedures.
4. Have the Solana transaction flow and any future programs independently reviewed/audited.
5. Review applicable Cambodian and other relevant laws, consumer disclosures, tax obligations, sanctions screening and payment/financial-services rules with qualified counsel.
6. Test fees, failed transactions, wallet disconnects, RPC errors and edge cases on Devnet.
7. Only then plan a separate, deliberate Mainnet release. Do not simply change the RPC endpoint and assume the product is production-ready.
