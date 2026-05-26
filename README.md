# static-frontend

React frontend for Static Exchange — a multi-chain wallet connect and swap UI.

Supports Ethereum (via WalletConnect / Web3Modal), Polygon, Solana (Backpack), and Tron. Talks to the Static GraphQL API.

## Stack

- React 18 + TypeScript (Create React App)
- Apollo Client for GraphQL
- Web3Modal / ethers for EVM chains
- `@solana/wallet-adapter-*` for Solana
- Tailwind CSS
- Capacitor (mobile shell)

## Getting started

```bash
bun install        # or: npm install / yarn install
bun start          # runs react-scripts start on :3000
```

## Environment

Create a `.env` file at the repo root. The required variables (e.g. `REACT_APP_WALLET_CONNECT_PROJECT_ID`) are documented in Notion:

https://www.notion.so/Static-frontend-env-9e7224d8da0d4979857e04b8bf7f1f31?pvs=4

## Scripts

| Command       | Description                          |
| ------------- | ------------------------------------ |
| `bun start`   | Start the dev server                 |
| `bun build`   | Production build to `build/`         |
| `bun test`    | Run tests in watch mode              |
| `bun eject`   | Eject CRA config (one-way)           |

## Project layout

```
src/
  App.tsx              Apollo + Web3Modal providers
  Chain.tsx            Chain selector
  Connect.tsx          Wallet connect UI
  Swap.tsx             Swap flow
  Order.tsx            Order detail view
  SolAddress.tsx       Solana receive address
  PolygonAddress.tsx   Polygon receive address
  constants.ts         Chain / token constants
```
