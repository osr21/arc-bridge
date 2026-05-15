# Architecture

  ## Overview

  Arc Bridge is a pure frontend dApp. There is no backend server. All contract interactions happen client-side through the user's connected wallet.

  ```
  User Browser
    └── Arc Bridge (React/Vite)
          ├── RainbowKit          → wallet connection (MetaMask, WalletConnect, etc.)
          ├── wagmi v2            → React hooks for contract reads/writes
          ├── viem v2             → low-level EVM interactions
          └── TanStack Query      → async state, caching
                │
                ▼
          User's Wallet (MetaMask / WalletConnect)
                │  signs transactions
                ▼
          CCTP Contracts (Circle-deployed, per-chain)
                ├── TokenMessenger.depositForBurn()
                └── MessageTransmitter.receiveMessage()
                
          Circle Iris API (attestation)
                └── GET /attestations/{messageHash}
  ```

  ## Bridge Flow

  ```
  Source Chain                    Circle                  Destination Chain
       │                             │                           │
       │  1. transfer fee to         │                           │
       │     treasury wallet         │                           │
       │                             │                           │
       │  2. approve(TokenMessenger) │                           │
       │                             │                           │
       │  3. depositForBurn()        │                           │
       │     emits MessageSent       │                           │
       │─────────────────────────────▶                           │
       │                    4. detect burn,                      │
       │                       wait for finality                 │
       │                       sign attestation                  │
       │                             │                           │
       │  5. app polls               │                           │
       │     /attestations/{hash}    │                           │
       │◀────────────────────────────│                           │
       │                             │                           │
       │                             │  6. receiveMessage()      │
       │                             │     verifies attestation  │
       │                             │─────────────────────────▶│
       │                             │                       mints USDC
  ```

  ## Key Files

  | File | Purpose |
  |---|---|
  | `src/lib/cctp-config.ts` | Chain configs, ABIs, contract addresses, treasury address, fee config |
  | `src/lib/cctp-bridge.ts` | Core functions: calculateFee, collectFee, approveUSDC, burnUSDC, getMessageDataFromTx, pollAttestation, mintUSDC |
  | `src/lib/wagmi-config.ts` | wagmi config, RainbowKit setup, Arc Testnet custom chain definition |
  | `src/pages/bridge/index.tsx` | Main bridge UI — chain selection, amount input, fee breakdown, step tracker |
  | `src/pages/recover/index.tsx` | Recovery tool — resume interrupted bridges via burn tx hash |
  | `src/App.tsx` | Router, providers (wagmi, RainbowKit, TanStack Query) |

  ## Fee Architecture

  Fees are collected in a separate USDC transfer before the CCTP burn:

  ```typescript
  // cctp-bridge.ts
  export function calculateFee(amount: bigint): { fee: bigint; bridgeAmount: bigint } {
    const fee = (amount * BigInt(FEE_BPS)) / 10000n;  // FEE_BPS = 10 (0.1%)
    const actualFee = fee < MIN_FEE_USDC ? MIN_FEE_USDC : fee;
    const safeFee = actualFee >= amount ? 0n : actualFee;
    return { fee: safeFee, bridgeAmount: amount - safeFee };
  }
  ```

  Note: Fee is collected before burn. If the burn fails after fee collection, the fee is not refunded. This is a known limitation of the frontend fee model (Option 1). The planned Option 2 smart contract will make fee collection atomic with the burn.
  