# Adding New Chains

  ## When Arc Testnet CCTP Goes Live

  When Circle officially deploys CCTP to Arc Testnet, update `src/lib/cctp-config.ts`:

  1. Replace the placeholder contract addresses
  2. Confirm the official CCTP domain ID
  3. Remove the `comingSoon: true` flag

  ```typescript
  // src/lib/cctp-config.ts
  {
    id: 5042002,
    name: "Arc Testnet",
    shortName: "Arc",
    domain: 9,                   // confirm official domain ID
    rpcUrl: "https://rpc.testnet.arc.network",
    blockExplorer: "https://testnet.arcscan.app",
    usdcAddress: "0x...",        // replace with official address
    tokenMessengerAddress: "0x...",   // replace with official address
    messageTransmitterAddress: "0x...", // replace with official address
    iconUrl: "https://docs.arc.io/favicon.ico",
    isTestnet: true,
    // comingSoon: true,         // remove this line
  },
  ```

  ## Adding Any New Chain

  1. Find the official CCTP contract addresses at [developers.circle.com/stablecoins/docs/cctp-protocol-contract](https://developers.circle.com/stablecoins/docs/cctp-protocol-contract)

  2. Add the chain config to `CCTP_CHAINS` in `cctp-config.ts`

  3. Add the chain to the wagmi config in `wagmi-config.ts`:

  ```typescript
  import { newChain } from "wagmi/chains";

  export const wagmiConfig = getDefaultConfig({
    chains: [...existingChains, newChain],
    transports: {
      ...existingTransports,
      [newChain.id]: http("https://your-rpc-url"),
    },
  });
  ```

  4. If it's a custom chain not in wagmi's built-in list, define it with `defineChain` from viem (see Arc Testnet as an example in `wagmi-config.ts`)

  ## Circle's Official CCTP Chain List

  | Chain | Domain | Mainnet Supported |
  |---|---|---|
  | Ethereum | 0 | Yes |
  | Avalanche | 1 | Yes |
  | Optimism | 2 | Yes |
  | Arbitrum | 3 | Yes |
  | Noble (Cosmos) | 4 | Yes |
  | Solana | 5 | Yes |
  | Base | 6 | Yes |
  | Polygon PoS | 7 | Yes |
  | Sui | 8 | Yes |
  | Arc | 9 | Pending |
  