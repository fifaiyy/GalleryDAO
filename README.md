# GalleryDAO

Visual arts governance with portfolio-based evaluation and reputation-weighted community award selection.

GalleryDAO is a decentralized autonomous organization built on the Stacks blockchain that empowers visual artists and curators to govern a shared gallery ecosystem. Artists submit portfolios for community review, earn reputation through peer evaluation, and participate in award selection through a weighted voting system that reflects demonstrated expertise and contribution history.

---

## Table of Contents

- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Installation](#installation)
- [Usage Examples](#usage-examples)
- [Contract Functions Documentation](#contract-functions-documentation)
- [Deployment Guide](#deployment-guide)
- [Security Notes](#security-notes)

---

## Features

**Portfolio-Based Membership and Evaluation**
Artists join the DAO by submitting a portfolio for review. Portfolios are assessed by existing community members, and acceptance is determined by collective evaluation scores rather than token holdings alone. This ensures that membership reflects artistic merit and community trust.

**Reputation-Weighted Voting**
Each member accumulates a reputation score over time through consistent participation, quality portfolio submissions, and accurate peer evaluations. When the community votes on proposals or award recipients, votes are weighted by the voter's reputation score, giving greater influence to long-standing and trusted contributors.

**Community Award Selection**
The DAO holds periodic award cycles during which any member may nominate artists for recognition. Award selection is conducted via reputation-weighted governance votes, ensuring that recognized artists reflect the collective judgment of the most engaged and knowledgeable community members.

**On-Chain Governance Proposals**
Members can raise governance proposals to modify DAO parameters such as evaluation criteria, award cycle duration, reputation decay rates, and membership thresholds. Proposals pass or fail based on reputation-weighted supermajority thresholds.

**Transparent Reputation Ledger**
All reputation scores, portfolio submission records, evaluation histories, and vote tallies are stored on-chain and fully auditable by any observer, providing accountability and transparency to the governance process.

**Clarinet-Compatible Test Environment**
The project ships with a Clarinet SDK test harness and Vitest configuration, enabling local simulation of the full contract lifecycle before deployment.

---

## Technical Specifications

| Property | Value |
|---|---|
| Blockchain | Stacks |
| Smart Contract Language | Clarity 3 |
| Epoch | Latest (Stacks 3.x) |
| Clarinet SDK | @hirosystems/clarinet-sdk ^3.6.0 |
| Stacks Transactions Library | @stacks/transactions ^7.2.0 |
| Test Framework | Vitest ^3.2.4 |
| Test Environment | vitest-environment-clarinet ^2.3.0 |
| Contract File | GalleryDAO_contract/contracts/GalleryDAO.clar |
| Clarinet Project Config | GalleryDAO_contract/Clarinet.toml |

**Clarity Version:** The contract targets Clarity 3, which introduces post-conditions improvements, enhanced type inference, and additional native functions compared to earlier versions.

**Analysis Passes:** The Clarinet REPL is configured with the `check_checker` analysis pass enabled in non-strict mode. `trusted_sender`, `trusted_caller`, and `callee_filter` checks are disabled, which is appropriate for a DAO contract where the principal calling a function is not inherently trusted and all authorization must be verified within the contract itself.

---

## Installation

### Prerequisites

Ensure the following tools are installed on your system before proceeding.

- [Node.js](https://nodejs.org/) version 18 or higher
- [npm](https://www.npmjs.com/) version 9 or higher
- [Clarinet](https://github.com/hirosystems/clarinet) version 2.x or higher

Install Clarinet via the Hiro installer or Homebrew:

```bash
# macOS via Homebrew
brew install clarinet

# Or via the universal installer script
curl -L https://install.hiro.so/clarinet | sh
```

Verify the installation:

```bash
clarinet --version
```

### Clone the Repository

```bash
git clone <repository-url>
cd GalleryDAO
```

### Install JavaScript Dependencies

The test suite depends on Node.js packages. Install them from inside the contract project directory:

```bash
cd GalleryDAO_contract
npm install
```

### Verify the Contract

Run the Clarinet syntax and type checker to confirm the contract is valid before testing or deployment:

```bash
clarinet check
```

A successful check produces no errors and exits with code 0.

---

## Usage Examples

### Running the Test Suite

From inside the `GalleryDAO_contract` directory:

```bash
# Run all tests once
npm test

# Run tests with coverage and cost analysis reports
npm run test:report

# Watch mode: re-run tests automatically on file changes
npm run test:watch
```

### Opening the Clarinet Console

The Clarinet REPL lets you call contract functions interactively in a local simulated network:

```bash
cd GalleryDAO_contract
clarinet console
```

Inside the console you can call public functions directly. For example, after the contract is fully implemented:

```clarity
;; Submit a portfolio as wallet_1
(contract-call? .GalleryDAO submit-portfolio "ipfs://Qm...")

;; Evaluate a pending portfolio as a reputation-holding member
(contract-call? .GalleryDAO evaluate-portfolio 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRCBGD7R u5)

;; Nominate an artist for an award in the current cycle
(contract-call? .GalleryDAO nominate-for-award 'ST2CY5V39NHDPWSXMW9QDT3HC3GD6Q6XX4CFRK9AG u1)

;; Cast a reputation-weighted vote for a nominated artist
(contract-call? .GalleryDAO vote-for-award u1)

;; Read the reputation score of a member
(contract-call? .GalleryDAO get-reputation 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRCBGD7R)

;; Read the current award cycle information
(contract-call? .GalleryDAO get-current-cycle)
```

### Interacting via the Stacks Transactions Library

For front-end or script-based interaction, use `@stacks/transactions`:

```javascript
import {
  makeContractCall,
  broadcastTransaction,
  stringAsciiCV,
  uintCV,
  standardPrincipalCV,
  AnchorMode,
} from "@stacks/transactions";
import { StacksTestnet } from "@stacks/network";

const network = new StacksTestnet();

const txOptions = {
  contractAddress: "ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRCBGD7R",
  contractName: "GalleryDAO",
  functionName: "submit-portfolio",
  functionArgs: [stringAsciiCV("ipfs://QmYourPortfolioCIDHere")],
  senderKey: "your-private-key-hex",
  network,
  anchorMode: AnchorMode.Any,
};

const transaction = await makeContractCall(txOptions);
const broadcastResponse = await broadcastTransaction(transaction, network);
console.log(broadcastResponse.txid);
```

---

## Contract Functions Documentation

The GalleryDAO contract is organized into the following functional areas. All authorization checks are enforced within the contract itself; no external ownership proxy is assumed.

### Portfolio Management

#### `submit-portfolio`

Allows any principal to submit a portfolio for membership consideration. The portfolio content is referenced by an off-chain URI (for example, an IPFS CID). The submission is recorded on-chain and enters a pending evaluation queue.

- **Parameters:** `portfolio-uri (string-ascii)` - a URI pointing to the portfolio content
- **Returns:** `(ok uint)` - the assigned portfolio ID on success
- **Authorization:** Any principal; a principal may not resubmit while a pending submission exists
- **Side Effects:** Creates a portfolio record, emits a submission event

#### `evaluate-portfolio`

Allows a DAO member with sufficient reputation to submit a numeric evaluation score for a pending portfolio. Once enough evaluations are collected, the portfolio is either approved or rejected according to the configured threshold.

- **Parameters:** `portfolio-id (uint)`, `score (uint)` - evaluation score within the allowed range
- **Returns:** `(ok bool)` - true if the portfolio status was finalized after this evaluation
- **Authorization:** Caller must be an active DAO member; callers cannot evaluate their own portfolio
- **Side Effects:** Records the evaluation, may update portfolio status, adjusts evaluator reputation

#### `get-portfolio`

Read-only function that returns full details for a portfolio record.

- **Parameters:** `portfolio-id (uint)`
- **Returns:** `(optional { submitter: principal, uri: string-ascii, status: uint, total-score: uint, evaluation-count: uint })`

### Membership

#### `get-member`

Returns membership details for a given principal.

- **Parameters:** `member: principal`
- **Returns:** `(optional { joined-at: uint, reputation: uint, portfolio-id: uint, active: bool })`

#### `is-member`

Read-only predicate that returns whether a principal is an active DAO member.

- **Parameters:** `account: principal`
- **Returns:** `bool`

### Reputation

#### `get-reputation`

Returns the current reputation score of a principal.

- **Parameters:** `account: principal`
- **Returns:** `(optional uint)`

Reputation increases when a member's evaluations align with community consensus and when they actively participate in governance. Reputation may decay over configurable time windows if a member is inactive, ensuring voting power reflects current engagement.

### Award Cycles

#### `start-award-cycle`

Initiates a new award cycle. Only callable by the contract administrator or through a passed governance proposal. A cycle has a fixed nomination period followed by a voting period.

- **Parameters:** none
- **Returns:** `(ok uint)` - the new cycle ID
- **Authorization:** Contract administrator or authorized governance pathway

#### `nominate-for-award`

Allows any active member to nominate another member for recognition within the current open nomination period.

- **Parameters:** `nominee: principal`, `category-id: uint`
- **Returns:** `(ok bool)`
- **Authorization:** Caller must be an active member; a member may not nominate themselves

#### `vote-for-award`

Casts a reputation-weighted vote for a nominated principal in the current voting period. A member may cast one vote per category per cycle.

- **Parameters:** `nomination-id: uint`
- **Returns:** `(ok bool)`
- **Authorization:** Caller must be an active member with reputation above the minimum voting threshold

#### `finalize-award-cycle`

Closes the current award cycle, tallies reputation-weighted votes, and records the award recipients on-chain.

- **Parameters:** none
- **Returns:** `(ok (list 10 principal))` - list of award recipients by category
- **Authorization:** Callable by any member after the voting period has elapsed

#### `get-current-cycle`

Returns metadata for the currently active award cycle.

- **Returns:** `(optional { cycle-id: uint, phase: uint, nominations-end: uint, voting-end: uint })`

#### `get-cycle-results`

Returns the finalized results for a completed award cycle.

- **Parameters:** `cycle-id: uint`
- **Returns:** `(optional { winners: (list 10 principal), total-votes-cast: uint })`

### Governance Proposals

#### `create-proposal`

Submits a governance proposal to change a DAO parameter. Proposals enter a voting period immediately.

- **Parameters:** `description: (string-ascii)`, `param-key: (string-ascii)`, `param-value: uint`
- **Returns:** `(ok uint)` - the proposal ID
- **Authorization:** Active member with reputation above the proposal threshold

#### `vote-on-proposal`

Casts a reputation-weighted vote in favor of or against a governance proposal.

- **Parameters:** `proposal-id: uint`, `vote-for: bool`
- **Returns:** `(ok bool)`
- **Authorization:** Active member; one vote per member per proposal

#### `execute-proposal`

Executes a passed proposal, applying the parameter change to contract state.

- **Parameters:** `proposal-id: uint`
- **Returns:** `(ok bool)`
- **Authorization:** Callable by any member after voting period ends and the proposal has passed

#### `get-proposal`

Returns the full details of a governance proposal.

- **Parameters:** `proposal-id: uint`
- **Returns:** `(optional { proposer: principal, description: string-ascii, param-key: string-ascii, param-value: uint, votes-for: uint, votes-against: uint, status: uint, created-at: uint })`

### DAO Configuration (Read-Only)

#### `get-config`

Returns the current set of configurable DAO parameters.

- **Returns:** `{ min-reputation-to-vote: uint, min-reputation-to-propose: uint, evaluation-threshold: uint, evaluation-count-required: uint, nomination-period-length: uint, voting-period-length: uint, proposal-quorum: uint, proposal-pass-threshold: uint }`

---

## Deployment Guide

### Local Devnet Deployment

Clarinet includes a built-in local Devnet that emulates the Stacks blockchain. Use this for full integration testing before moving to Testnet.

```bash
cd GalleryDAO_contract

# Start the local Devnet
clarinet integrate
```

This command reads `settings/Devnet.toml`, boots a local Bitcoin node and Stacks node, and deploys all contracts listed in `Clarinet.toml` automatically. Contract addresses on Devnet are deterministic based on the deployer wallet configured in `Devnet.toml`.

### Testnet Deployment

1. Obtain Testnet STX tokens from the [Stacks Testnet Faucet](https://explorer.hiro.so/sandbox/faucet?chain=testnet).

2. Add your deployer private key to `settings/Testnet.toml` under the `[accounts.deployer]` section. Never commit private keys to version control.

3. Deploy with Clarinet:

```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

Clarinet generates a deployment plan file in `deployments/` describing the transaction order. Review it before applying.

4. Confirm the deployment on the [Testnet Explorer](https://explorer.hiro.so/?chain=testnet) by searching for the deployer address.

### Mainnet Deployment

1. Ensure the contract has been audited and all tests pass on Testnet.

2. Add your Mainnet deployer key to `settings/Mainnet.toml`. Use a hardware wallet or secure key management system. Never expose Mainnet private keys in plaintext files committed to a repository.

3. Generate and review the deployment plan:

```bash
clarinet deployments generate --mainnet
```

4. Apply the deployment:

```bash
clarinet deployments apply --mainnet
```

5. Verify the deployed contract on the [Stacks Mainnet Explorer](https://explorer.hiro.so/).

### Contract Address Reference

After deployment, the contract is accessible at:

```
<deployer-address>.GalleryDAO
```

Update any front-end configuration or integration scripts to reference the confirmed contract address.

---

## Security Notes

**Authorization Enforcement**
Every state-changing public function must verify the caller's identity and membership status before executing. The `check_checker` Clarinet analysis pass is enabled to surface unchecked data flow issues during development. Review all principal comparisons and ensure no administrative pathway can be triggered by an arbitrary caller.

**Reputation Score Integrity**
Reputation scores are computed and stored entirely on-chain. Any off-chain input used to influence scores (for example, portfolio URIs) is treated as untrusted data. The contract must validate all numeric inputs against defined bounds to prevent integer overflow or underflow, which Clarity's native checked arithmetic handles by default.

**Vote Weight Manipulation**
Because votes are weighted by reputation, an adversary who accumulates reputation rapidly through gaming the evaluation system could gain disproportionate influence. Implement rate limiting on reputation gains, require a minimum membership age before a member's votes are weighted, and consider reputation caps per voting cycle.

**Sybil Resistance**
Portfolio-based admission adds a qualitative barrier to Sybil attacks compared to token-gated DAOs, but does not eliminate them. Consider requiring a minimum STX deposit at portfolio submission time, returned upon rejection or burned upon acceptance, to increase the cost of creating multiple identities.

**Reentrancy**
Clarity is inherently non-reentrant: a contract cannot call itself recursively, and inter-contract calls resolve before the calling function continues. However, if GalleryDAO integrates with external contracts (for example, an NFT contract for award certificates), validate all return values and handle error cases explicitly.

**Upgrade Path**
Clarity contracts are immutable once deployed. There is no built-in proxy or upgrade mechanism. All parameter changes must be handled through on-chain governance proposals that modify data variables. For structural logic changes, a new contract version must be deployed and a migration procedure executed. Design the initial contract with this constraint in mind and avoid hard-coding values that may need to change.

**Key Management**
Deployment private keys must never be stored in plaintext configuration files that are committed to version control. Use environment variables or a secrets manager. The `.gitignore` at the root of this repository excludes sensitive Clarinet settings files; verify this exclusion is in place before pushing to any remote.

**Audit Recommendation**
Before Mainnet deployment, engage an independent Clarity security auditor to review the contract for logic errors, authorization bypasses, and economic attack vectors specific to the reputation and award mechanics.

---

## Project Structure

```
GalleryDAO/
├── README.md
├── .gitignore
└── GalleryDAO_contract/
    ├── Clarinet.toml                  # Clarinet project configuration
    ├── package.json                   # Node.js test dependencies
    ├── vitest.config.js               # Vitest configuration
    ├── tsconfig.json                  # TypeScript configuration
    ├── contracts/
    │   └── GalleryDAO.clar            # Main smart contract
    ├── tests/
    │   └── GalleryDAO.test.ts         # Contract test suite
    └── settings/
        ├── Devnet.toml                # Local development network settings
        ├── Testnet.toml               # Stacks Testnet settings
        └── Mainnet.toml               # Stacks Mainnet settings
```

---

## Resources

- [Stacks Documentation](https://docs.stacks.co)
- [Clarity Language Reference](https://docs.stacks.co/clarity/introduction)
- [Clarinet Documentation](https://docs.hiro.so/stacks/clarinet)
- [Clarinet JS SDK](https://docs.hiro.so/stacks/clarinet-js-sdk)
- [Stacks Explorer](https://explorer.hiro.so)
- [Stacks Testnet Faucet](https://explorer.hiro.so/sandbox/faucet?chain=testnet)
