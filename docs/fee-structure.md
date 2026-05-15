# Fee Structure

  ## Current Model: Frontend Fee (Option 1)

  Arc Bridge charges a **0.1% protocol fee** on each bridge transaction. The fee is collected as a USDC transfer to the treasury wallet before the CCTP burn.

  ### Fee Calculation

  ```
  Fee = max(amount × 0.1%, minimum fee)
  Minimum fee = 0.01 USDC
  Bridge amount = total amount − fee
  ```

  ### Example

  | Amount | Fee (0.1%) | You Receive |
  |---|---|---|
  | 10 USDC | 0.01 USDC | 9.99 USDC |
  | 100 USDC | 0.10 USDC | 99.90 USDC |
  | 1,000 USDC | 1.00 USDC | 999.00 USDC |
  | 10,000 USDC | 10.00 USDC | 9,990.00 USDC |

  ### Treasury Wallet

  `0xdb5019b8dfbccef8906c39b16a4870082eabbc4c`

  ### Revenue Potential

  | Monthly Volume | Revenue at 0.1% |
  |---|---|
  | $100K | $100 |
  | $1M | $1,000 |
  | $10M | $10,000 |
  | $100M | $100,000 |

  ## Planned: Smart Contract Fee (Option 2)

  For institutional users, the fee will be enforced on-chain via a wrapper contract:

  ```solidity
  contract ArcBridgeFee {
      address public treasury;
      uint256 public feeBps = 10; // 0.1%

      function bridgeWithFee(uint256 amount, uint32 destDomain, bytes32 mintRecipient) external {
          uint256 fee = (amount * feeBps) / 10000;
          USDC.transferFrom(msg.sender, treasury, fee);
          USDC.approve(tokenMessenger, amount - fee);
          tokenMessenger.depositForBurn(amount - fee, destDomain, mintRecipient, address(USDC));
      }
  }
  ```

  Benefits over Option 1:
  - Fee is enforced at the protocol level — cannot be bypassed by forking the UI
  - Fee collection is visible on-chain and auditable
  - Institutional users can verify the fee logic independently
  - Future governance: fee rate can be updated via contract ownership
  