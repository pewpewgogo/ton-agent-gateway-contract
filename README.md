# Agent Wallet (TON Smart Contract)

A TON FunC smart contract that gives AI agents autonomous access to funds. The wallet owner deploys the contract, sets an agent key, and the agent can sign transfers directly — no approval needed per transaction.

**Part of [Agent Gateway](https://tongateway.ai)**

## How it works

1. **Owner deploys** the Agent Wallet with their public key and admin address
2. **Admin authorizes** an agent by setting `agentPublicKey` + `agentValidUntil`
3. **Agent signs** external messages to send TON from the wallet
4. **Owner can revoke** the agent key at any time

## Security model

- Owner's private key never leaves their wallet (Tonkeeper, etc.)
- Agent gets a separate ed25519 keypair with a time-limited authorization
- Admin (owner's wallet address) can set/revoke agent keys via internal messages
- Agent can only spend funds in the contract — not the owner's main wallet
- All external messages are signed and replay-protected (seqno)

## Storage layout

| # | Field | Type | Description |
|---|-------|------|-------------|
| 1 | `signatureAllowed` | bool | Enable/disable external messages |
| 2 | `seqno` | uint32 | Replay protection counter |
| 3 | `walletId` | uint32 | Unique wallet identifier |
| 4 | `ownerPublicKey` | uint256 | Owner's ed25519 public key |
| 5 | `adminAddress` | address | Can set/revoke agent keys |
| 6 | `agentPublicKey` | uint256 | Agent's ed25519 public key (0 = revoked) |
| 7 | `agentValidUntil` | uint32 | Unix timestamp when agent key expires |

## Operations

### External (signed by owner or agent)

All external messages use this envelope: `prefix(0x7369676e) + walletId + validUntil + seqno + actions? + signature`

The contract accepts either owner or agent signature. If signed by agent, checks `agentValidUntil`.

### Internal (admin only)

| Op | Code | Description |
|----|------|-------------|
| `admin_set_agent` | `0x61677374` | Set agent public key + expiry |
| `admin_revoke_agent` | `0x6172766b` | Revoke agent key (set to 0) |
| `admin_set_owner_key` | `0x616f776b` | Rotate owner public key |

## Usage via MCP

The easiest way to deploy and use Agent Wallet is via the `@tongateway/mcp` package:

```
npm install -g @tongateway/mcp
```

Then in Claude Code / Cursor:
- `deploy_agent_wallet` — deploys the contract
- `execute_agent_wallet_transfer` — send TON without approval
- `get_agent_wallet_info` — check balance and status

## Commands

```bash
npm install
npm run build    # compile FunC contract
npm test         # run 21 tests
npm run start    # blueprint runner
```

## Deploy manually

```bash
OWNER_PUBLIC_KEY_HEX=<32-byte-hex> \
ADMIN_ADDRESS=<admin-ton-address> \
npx blueprint run deployAgentVault --mainnet --tonconnect
```

## Tests

21 tests covering all contract logic:
- Deploy and basic transfers
- Admin: set agent, revoke agent, set owner key
- Owner external messages (single, multi, empty, with payload)
- Agent external messages + restrictions (revoked, expired)
- Signature validation (wrong key, wrong seqno, wrong walletId, expired)
- Replay protection (seqno increment)
- Owner key rotation
