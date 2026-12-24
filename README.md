# EmosiFloww

A Next.js prototype for creating multimedia time capsules, exploring decentralized storage, scheduled unlocking and NFT-based ownership.

## Overview

- Create image, video, audio and document capsules through a wallet-connected interface.
- Experiment with client-side encryption, Walrus storage and Solidity smart contracts.
- Explore NFT metadata, decoding and scheduling through the app's dedicated pages.
- Optional Python memory-agent experiments are documented in [memory-agents/README.md](memory-agents/README.md).

This is an experimental system, not a secure vault or production custody application. Use only synthetic, non-sensitive content and test wallets; do not rely on it for confidential or irreversible storage.

## Stack

Next.js 15, React 19, TypeScript, Tailwind CSS, ethers.js, Hedera SDK, CryptoJS, Walrus and Solidity.

## Local development

```bash
npm ci
npm run dev
```

Open `http://localhost:3000`. Review the deployment and contract settings in `src/lib/` before interacting with a network. Use a test wallet and test infrastructure.

```bash
npm run lint
npm run build
```

## Project structure

- `src/app/`: app pages and views
- `src/components/`: interface components
- `src/lib/`: wallet, encryption, NFT and scheduling utilities
- `contracts/`: Solidity contract source
- `memory-agents/`: Python experiments

## License

MIT (as stated in the original project documentation).
