# Multi-chain configuration and broadcast targets

The chain registry lives in `src/lib/multichain.ts` and is exposed over HTTP
by `src/routes/chains.ts` under `/v1/chains`. It holds three fixed chain
entries: `stellar`, `ethereum`, and `polygon`. There is no endpoint or
environment variable for adding a fourth chain; a new chain id needs a code
change to the `ChainId` type, the default registry, and a submission
implementation.

Only Stellar has a real submission path. Ethereum and Polygon are registry
entries that can be configured and listed, but score updates are not sent to
them. Requesting one as a broadcast target returns `501 Not Implemented`
instead of a made-up transaction hash.

## Configured networks

Defaults are read from the environment once, when the process starts:

| Chain id   | Name             | Symbol  | RPC environment variable | Enabled by default               | Contract environment variable |
| ---------- | ---------------- | ------- | ------------------------ | -------------------------------- | ----------------------------- |
| `stellar`  | Stellar          | `XLM`   | `STELLAR_RPC_URL`        | Yes, always                      | None                          |
| `ethereum` | Ethereum Mainnet | `ETH`   | `ETH_RPC_URL`            | Only when `ETH_RPC_URL` is set   | `ETH_CONTRACT_ADDRESS`        |
| `polygon`  | Polygon          | `MATIC` | `POLYGON_RPC_URL`        | Only when `POLYGON_RPC_URL` is set | `POLYGON_CONTRACT_ADDRESS`  |

When `STELLAR_RPC_URL` is unset, the Stellar entry shows
`https://soroban-testnet.stellar.org`. When an EVM RPC variable is unset,
that entry has an empty `rpcUrl` and `enabled: false`. Setting the RPC
variable is what enables the entry at startup; setting only the contract
address does not.

Each entry has the same shape:

```json
{
  "id": "stellar",
  "name": "Stellar",
  "rpcUrl": "https://soroban-testnet.stellar.org",
  "nativeSymbol": "XLM",
  "enabled": true
}
```

`contractAddress` is present only when one is configured.

## Configuration example

No credentials are needed for the chain registry itself:

```bash
# Registry entry shown by GET /v1/chains. Keep this on the same endpoint
# as RPC_URL below so the listing matches where submissions actually go.
STELLAR_RPC_URL=https://soroban-testnet.stellar.org

# Optional registry entries. Setting an RPC URL enables that entry at
# startup, but neither chain can receive score broadcasts yet.
ETH_RPC_URL=https://eth-rpc.example.com
ETH_CONTRACT_ADDRESS=
POLYGON_RPC_URL=https://polygon-rpc.example.com
POLYGON_CONTRACT_ADDRESS=
```

The Stellar submission itself is configured separately, as described in
[SETUP.md](./SETUP.md):

```bash
STELLAR_NETWORK=testnet
RPC_URL=https://soroban-testnet.stellar.org
PROJECT_REGISTRY_CONTRACT_ID=
ADMIN_SECRET_KEY=
```

`RPC_URL`, `STELLAR_NETWORK`, `PROJECT_REGISTRY_CONTRACT_ID`, and
`ADMIN_SECRET_KEY` are what `updateImpactScore` in `src/lib/registry.ts`
actually uses, through `src/config.ts` and `src/lib/stellar.ts`.
`STELLAR_RPC_URL` and the `rpcUrl` / `contractAddress` fields on a registry
entry do not retarget that submission. If you move Stellar to another
endpoint or network, change `RPC_URL` and `STELLAR_NETWORK` for the
submission and `STELLAR_RPC_URL` so the registry listing stays truthful.

Do not put an API key or other credential inside a chain RPC URL.
`GET /v1/chains` and `GET /v1/chains/:id` are public reads and return the
configured `rpcUrl` as stored.

## Reading and updating the registry

```http
GET /v1/chains
GET /v1/chains/:id
```

`GET /v1/chains` returns every entry plus the ids currently enabled:

```json
{
  "chains": [
    {
      "id": "stellar",
      "name": "Stellar",
      "rpcUrl": "https://soroban-testnet.stellar.org",
      "nativeSymbol": "XLM",
      "enabled": true
    },
    {
      "id": "ethereum",
      "name": "Ethereum Mainnet",
      "rpcUrl": "",
      "nativeSymbol": "ETH",
      "enabled": false
    },
    {
      "id": "polygon",
      "name": "Polygon",
      "rpcUrl": "",
      "nativeSymbol": "MATIC",
      "enabled": false
    }
  ],
  "enabled": ["stellar"]
}
```

An unknown id on `GET /v1/chains/:id` returns `404` with a `not_found`
error body.

Updates go through the admin route:

```http
PATCH /v1/chains/:id
Content-Type: application/json

{ "enabled": false }
```

`PATCH` requires the admin auth stack: IP whitelist, admin bearer token,
and HMAC request signing. The fields it accepts are:

| Field             | Accepted value                                                                 |
| ----------------- | ------------------------------------------------------------------------------ |
| `enabled`         | Boolean                                                                        |
| `rpcUrl`          | Public http(s) URL; loopback, private, link-local, and metadata targets are rejected |
| `contractAddress` | Valid Stellar contract strkey, or `null` to clear the stored address           |
| `name`            | Non-empty string, at most 200 characters                                       |

Only fields present in the body change; omitted fields keep their current
values. An invalid field returns `400`, and an unknown chain id returns
`404`. Note that `contractAddress` validation expects a Stellar strkey on
every chain, including the EVM entries, so an EVM contract address can only
come from the environment variables above, not from `PATCH`.

Registry updates are held in memory in the running process. They are not
written to the database or back to the environment, so a restart rebuilds
the registry from the environment defaults, and each running instance has
its own copy. Use the environment variables for configuration that must
survive a restart, and `PATCH` for a temporary change such as disabling an
entry until the next deploy.

## Broadcast targets

```http
POST /v1/chains/broadcast/:projectId
Content-Type: application/json

{ "chains": ["stellar"] }
```

This route uses the same admin auth stack as `PATCH`, because it signs and
submits a Soroban transaction with `ADMIN_SECRET_KEY` and spends the
signer's XLM. It computes the project's current credit quality and green
impact scores, then submits them to each target.

Target selection works as follows:

- Omit `chains`, or send an empty array, to target every currently enabled
  chain.
- Send `["stellar"]` to target Stellar only. This is the safe explicit
  form.
- If any requested target is not `stellar`, including an unknown id, the
  whole request returns `501 Not Implemented` and nothing is submitted,
  even if `stellar` is also in the list.
- Because the default is every enabled chain, enabling an EVM entry by
  setting `ETH_RPC_URL` or `POLYGON_RPC_URL` makes a broadcast with no
  `chains` field fail with `501`. Either pass `["stellar"]` explicitly or
  disable the EVM entry before broadcasting with defaults.
- Naming `stellar` explicitly submits even if the Stellar entry was
  disabled with `PATCH`; the enabled flag only controls the default target
  list. List each target once.

## Broadcast responses and failure behaviour

A broadcast that reaches submission returns the project id, the scores that
were sent, the targets processed, and one result per target:

```json
{
  "projectId": 1,
  "creditQuality": 85,
  "greenImpact": 70,
  "chains": ["stellar"],
  "results": [
    {
      "chain": "stellar",
      "status": "submitted",
      "txHash": "0123456789abcdef",
      "success": true
    }
  ]
}
```

Per-chain `status` is one of:

| Status            | Meaning                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| `submitted`       | The transaction was submitted; `txHash` holds the real hash and `success` is `true` |
| `failed`          | Submission was attempted and threw; `txHash` is empty, `success` is `false`, and `error` carries the failure message |
| `not_implemented` | The chain has no submission path; `txHash` is empty and `success` is `false` |

A failed Stellar submission does not fail the HTTP request. The route still
returns `200` with a `failed` result, so callers must check
`results[].status`, not only the HTTP status code. Targets are processed
one after another, and one target's failure is recorded in its own result
instead of stopping the rest.

Through the HTTP route, `not_implemented` results are not returned, because
non-Stellar targets are rejected with `501` before submission starts. The
per-chain `not_implemented` result is what the `broadcastToChains` library
function in `src/lib/multichain.ts` returns to in-process callers that pass
an EVM chain id directly. That function also drops unknown chain ids from
the target list instead of erroring, which is another reason HTTP callers
should rely on the route behaviour described above.
