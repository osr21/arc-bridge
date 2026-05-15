# Transaction Recovery

  ## When Do You Need Recovery?

  A bridge transaction can get stuck if:
  - You closed the browser tab after the USDC burn (Step 3) but before the mint (Step 5)
  - Your internet connection dropped during the attestation wait
  - The wallet switch to the destination chain failed

  In all these cases, the USDC has been burned on the source chain but **not yet minted** on the destination. The funds are not lost — Circle's attestation remains valid indefinitely.

  ## How to Recover

  1. Navigate to `/recover` (or click "Recover" in the app header)
  2. Select the **source chain** (where the burn happened)
  3. Select the **destination chain** (where USDC should arrive)
  4. Paste the **burn transaction hash** from Step 3 of your original bridge
  5. Optionally enter a recipient address (defaults to your connected wallet)
  6. Click **Look Up Transaction**

  The app will:
  1. Fetch the raw `MessageSent` event data from the burn transaction
  2. Poll Circle's Iris API until the attestation is ready
  3. Present a **Mint USDC** button once the attestation is confirmed
  4. Submit `receiveMessage()` on the destination chain to complete the mint

  ## Finding Your Burn Transaction Hash

  If you used Arc Bridge, check your wallet's transaction history on the source chain. The burn transaction calls `depositForBurn` on the TokenMessenger contract.

  Alternatively, look up your wallet address on the block explorer for the source chain:
  - Ethereum Sepolia: https://sepolia.etherscan.io
  - Avalanche Fuji: https://testnet.snowtrace.io
  - Arbitrum Sepolia: https://sepolia.arbiscan.io
  - Base Sepolia: https://sepolia.basescan.org

  ## Technical Details

  The recovery works by reading the raw `MessageSent` event log from the burn transaction:

  ```typescript
  // The MessageSent event topic
  "0x8c5261668696ce22758910d05bab8f186d6eb247ceac2af2e82c7dc17669b036"

  // event.data contains the raw message bytes
  // keccak256(messageBytes) = messageHash used for attestation lookup
  ```

  Circle's attestation API endpoint:
  ```
  GET https://iris-api-sandbox.circle.com/attestations/{messageHash}
  ```

  The `receiveMessage(messageBytes, attestation)` call on the destination chain verifies Circle's signature and mints the USDC.
  