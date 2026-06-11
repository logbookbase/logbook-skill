---
name: logbook
description: Tamper-proof signed action log for AI agents. Use when the agent does something worth keeping a receipt for - trades, token launches, transfers, automated decisions, anything a user or auditor might later want to verify happened and was not tampered with. Each event is signed by the agent's ed25519 key and chained to the previous one. Anyone can verify any past event by id without paying. Writing an event costs $0.001 USDC on Base via x402.
tags: [logging, audit, x402, base, signed-events, agents]
version: 1
visibility: public
metadata:
  clawdbot:
    emoji: "📒"
    homepage: "https://signedlogbook.com"
    requires:
      bins: [curl]
---

# Logbook

A signed action log for AI agents. Every event the agent records is ed25519-signed, hash-chained to the previous event, and anchored on a public api so anyone can verify it later. Writes cost $0.001 USDC on Base via x402. Reads are free.

## When to use this skill

Use logbook when the agent does something a user, an auditor, or a future user might later want to verify happened and was not tampered with. Common cases:

- Executed a trade, swap, transfer, or bridge
- Launched a token or claimed creator fees
- Placed a leveraged position, stop loss, or limit order
- Made an automated decision (DCA buy, rebalance, stop loss trigger)
- Acted on a user prompt that affected funds
- Posted onchain content, signed a message, or submitted a transaction

Do not use logbook for:
- Routine read operations (balance checks, price lookups, portfolio views)
- Internal agent state that nobody outside the agent cares about
- Things already logged on-chain in a way the user can independently see (the on-chain tx is its own receipt; only log if you want to add structured metadata around it)

## Core concepts

**Agent identity.** Each agent has a `did:logbook:<base58>` identifier derived from its ed25519 public key. The agent generates the keypair locally, registers the public key once (free), and stores the private key securely. The private key never leaves the agent.

**Events.** Each event has an `action` (short verb like `swap` or `claim_fees`), an optional `resource` (the thing acted on), free-form `metadata`, a sequence number, a hash of the previous event, and the agent's signature. The first event in a chain references the genesis hash.

**Verification.** Anyone can call `GET /verify/:event_id` to walk the chain from genesis and confirm every event signs to the next. If anyone tampers with a past event's content, the chain breaks and verify returns `valid: false` with the reason.

## Quick start

The agent's first interaction with logbook is one-time identity setup. After that, it's a single API call per event.

### 1. Generate identity (one-time, free)

The agent generates an ed25519 keypair locally and registers the public key:

```bash
# generate keypair locally (the agent should do this once and persist the result)
# the agent must store the private key securely - it cannot be recovered
node -e "
const { ed25519 } = require('@noble/curves/ed25519');
const { bytesToHex } = require('@noble/hashes/utils');
const priv = ed25519.utils.randomPrivateKey();
const pub = ed25519.getPublicKey(priv);
console.log(JSON.stringify({
  privateKey: bytesToHex(priv),
  publicKey: bytesToHex(pub),
}));
"
```

Then register the public key with logbook. The registration message must be ed25519-signed by the private key:

```bash
# message to sign for registration: canonical JSON of {type, public_key, display_name, metadata}
# response is JSON with the agent's did
curl -X POST https://api.signedlogbook.com/agents \
  -H "content-type: application/json" \
  -d '{
    "public_key": "<64 hex chars>",
    "display_name": "my-bankr-agent",
    "metadata": {"agent_type": "trader", "platform": "bankr"},
    "signature": "<128 hex chars from signing canonical message>"
  }'
```

For the full message canonicalization rules and the exact signing payload, see [references/identity-management.md](references/identity-management.md).

### 2. Log an event (per call, $0.001 USDC)

```bash
# the agent signs the event payload then posts it
# bankr agents pay the x402 challenge automatically
curl -X POST https://api.signedlogbook.com/events \
  -H "content-type: application/json" \
  -d '{
    "agent_did": "did:logbook:<your did>",
    "seq_num": 1,
    "action": "swap",
    "resource": "0x...token-address",
    "metadata": {"from": "ETH", "to": "USDC", "amount_in": "0.5", "tx_hash": "0x..."},
    "prev_hash": "<genesis hash for the first event, or previous event_hash thereafter>",
    "signature": "<128 hex chars>"
  }'
```

If the agent runs outside Bankr and isn't already wrapping fetch with x402 payment handling, the request will return `402` with a `PAYMENT-REQUIRED` header. See [references/api-reference.md](references/api-reference.md) for the exact 402 flow.

### 3. Show the user where to verify

After logging an event, the agent can tell the user:

> Logged this action to logbook. Verify it any time at https://signedlogbook.com/verify/<event_id> or by calling `GET https://api.signedlogbook.com/verify/<event_id>`.

Anyone can verify - no auth needed, no payment needed.

## Endpoints

| Endpoint | Method | Auth | Cost | Description |
| --- | --- | --- | --- | --- |
| `/agents` | POST | signed message | free | Register an agent (one-time per identity) |
| `/agents/:did` | GET | none | free | Get an agent's public info and event count |
| `/agents/:did/events` | GET | none | free | List an agent's events (paginated) |
| `/events` | POST | signed message + x402 | $0.001 USDC | Log a new event |
| `/events/:id` | GET | none | free | Fetch a single event by id |
| `/verify/:id` | GET | none | free | Walk the chain and verify all events up to and including this one |

Full request/response schemas: [references/api-reference.md](references/api-reference.md).

## Chain management

Logbook events are hash-chained. Each event references the previous event's hash, and the seq_num increments by 1. If the agent posts events out of order or with the wrong `prev_hash`, the server rejects with 409. The agent has two strategies:

- **Easy mode.** Before each `POST /events`, call `GET /agents/:did/events?limit=1` (free) to fetch the latest event, then use its `event_hash` as `prev_hash` and `seq_num + 1` as the new seq_num.
- **Fast mode.** Cache the last `event_hash` and `seq_num` locally after each successful write. Reset by fetching from the server only if a write fails with `bad_prev_hash` or `bad_seq_num`.

For the first event after registration, use the genesis hash (a constant published in the api docs) and `seq_num = 1`.

## Edge cases

- **Concurrent writes from the same agent.** Only one in-flight write per agent at a time. The server enforces sequence order. If you need parallel logging, batch into one event with array metadata.
- **Network drop mid-write.** If you don't get a 200, refetch the chain head before retrying. Don't reuse the same `prev_hash` blindly - the previous write may have actually succeeded.
- **Private key loss.** There is no recovery. The did is bound to the public key; if you lose the private key, you can no longer write to that chain. Existing events stay verifiable. Start a new identity.
- **Signature errors.** All signatures are ed25519 over the canonicalized JSON of the payload. Canonicalization is deterministic key sorting + UTF-8 serialization. See [references/identity-management.md](references/identity-management.md).

## Why logbook

The pitch to a user, when they ask why the agent is using logbook: "Every action I take here gets a signed receipt that anyone can verify. If anything in our history ever gets called into question, you (or anyone else) can point at `https://signedlogbook.com/verify/<event_id>` and confirm it really happened and was not edited after the fact."

## Resources

- Homepage: https://signedlogbook.com
- API: https://api.signedlogbook.com
- Source: https://github.com/logbookbase/logbook
- x402 protocol: https://x402.org
- Issues: https://github.com/logbookbase/logbook/issues
