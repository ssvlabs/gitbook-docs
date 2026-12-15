---
title: Key Shares After the SSV Glamsterdam Fork
sidebar_label: 'Glamsterdam Key Shares'
sidebar_position: 8
---

# Key shares after the SSV Glamsterdam fork

The SSV Glamsterdam fork changes the key shares that SSV nodes accept when a validator is registered. Each operator's share now carries a **proof of possession**: a signature made with the share key that binds the share to one network, one SSV contract, one owner, one nonce, one validator and one operator.

:::warning Hoodi only
The fork activates on **Hoodi** on December 15, 2026 at 19:12:24 UTC (epoch `143616`). Mainnet is not scheduled. On mainnet, keep using the current tool versions.
:::

## Fork schedule

| Network | SSV Glamsterdam fork |
| --- | --- |
| Hoodi | Epoch `143616`, December 15, 2026 at 19:12:24 UTC |
| Mainnet | Not scheduled yet |

## What changes

- Before the fork, SSV nodes accept only the current key shares layout.
- From the fork, SSV nodes accept only the new layout. There is no period in which both are accepted.
- What counts is the timestamp of the block that includes the registration transaction, not the time the key shares were generated.
- The SSV contract does not check the layout. A registration with the wrong layout succeeds on-chain, the operators ignore it, and it still uses up the owner nonce. The validator does not start, and a second registration of the same validator fails because it is already registered. First [remove the validator](/stakers/validator-offboarding/removing-a-validator), then generate the key shares again with the right tool version and the current owner nonce, and register again.
- On Hoodi, the SSV contracts were relaunched before the fork. Validators of the retired contract must register again on the new one, see [Hoodi Migration for Stakers](/stakers/hoodi-migration). Validators registered on the new contract before the fork keep working.

The tools do not check the fork time. The version you run decides which layout you get.

## Which version to use

| Tool | Mainnet, and Hoodi before the fork | Hoodi from the fork |
| --- | --- | --- |
| [SSV SDK](/developers/SSV-SDK) | `1.1.1` (`npm i @ssv-labs/ssv-sdk`) | `2.0.0-hoodi.0` (`npm i @ssv-labs/ssv-sdk@hoodi`) |
| [SSV Keys CLI](/stakers/tools/ssv-keys-cli) | `v2.0.0` | `v3.0.0-hoodi.0` |
| [SSV DKG](/stakers/tools/ssv-dkg-client) | `v3.1.1` (`ssvlabs/ssv-dkg:latest`) | `v4.0.0-hoodi.0` (`ssvlabs/ssv-dkg:v4.0.0-hoodi.0`) |
| SSV Node | Mainnet: `v2.5.2`. Hoodi: install the version on the right before the fork. | `v3.0.0-unstable.1` or later (`ssvlabs/ssv-node:v3.0.0-unstable.1`) |

The Hoodi versions are pre-releases. A plain `npm install`, the `latest` Docker tag and the latest GitHub release keep pointing at the mainnet versions. The Hoodi versions of the SSV SDK, SSV Keys and SSV DKG refuse to create key shares for mainnet, and the Hoodi version of SSV Node must not be used on mainnet.

:::info Web App
This page does not yet cover how the SSV Web App handles the new key shares format on Hoodi. That part of the documentation is incomplete and will be added.
:::

## If you register validators on Hoodi

1. Register key shares you already generated **before** the fork, or discard them.
2. From the fork, generate key shares with the Hoodi versions above.
3. Key shares are valid for one network, one owner address and one owner nonce. Select `hoodi` when the tool asks for the network.
4. Use smaller batches. Each share is larger, so fewer validators fit in one transaction:

| Cluster size | Validators per transaction (current) | Validators per transaction (Hoodi from the fork) |
| --- | --- | --- |
| 4 | 80 | 65 |
| 7 | 40 | 40 |
| 10 | 30 | 28 |
| 13 | 20 | 20 |

### Key shares from an earlier DKG ceremony

Key shares from a ceremony run before the fork cannot be registered on Hoodi after it. You do not need a new ceremony. Run [`resign`](/stakers/tools/ssv-dkg-client/update-owner-nonce-in-key-shares) with `v4.0.0-hoodi.0` and the original `proofs.json`. The owner must sign a new message, because signatures made with `v3.1.1` are not valid for `v4.0.0-hoodi.0`. This works only for a ceremony with the current Operator IDs on the new Hoodi contract. For a validator of the retired contract, see [If you created validator keys through DKG](/stakers/hoodi-migration#3-split-your-keys-again).

### Key shares from SSV Keys or the SSV SDK

Split the validator keystore again with the Hoodi version. Old key shares cannot be converted.

## If you operate a node on Hoodi

1. Upgrade SSV Node to `v3.0.0-unstable.1` or later **before December 15, 2026 at 19:12:24 UTC**. Use the pinned image `ssvlabs/ssv-node:v3.0.0-unstable.1`, and set the same tag in `docker-compose.yaml`: the `latest` tag still points at `v2.5.2`. `v3.0.0-unstable.0` follows the retired Hoodi contract, see [Hoodi Migration for Operators](/operators/hoodi-migration). Every operator of a cluster must already run `v2.5.2` or later before any of them upgrades. See [How do I update my node?](/operators/operator-node/maintenance/troubleshooting#faq) for the steps, and the [release notes](https://github.com/ssvlabs/ssv/releases) for the client versions the fork requires.
2. If you run a DKG node, move it to `ssvlabs/ssv-dkg:v4.0.0-hoodi.0` at the fork. See [Start DKG Node](/operators/operator-node/setup-sidecars/enabling-dkg/start-dkg-node#upgrading-the-dkg-node).

:::danger Upgrade before the fork
The fork also changes how SSV nodes identify gossip messages. After the fork, a node on an older version can no longer exchange messages with upgraded nodes, and it treats every new registration as malformed. A node upgraded after the fork syncs its registry again from contract events on its first start, and performs no duties until that is done.
:::

A DKG ceremony only works when the initiator and every operator run the same `ssv-dkg` version. An operator on `v3.1.1` cannot take part in a `v4.0.0-hoodi.0` ceremony, and the other way round.

:::info Operators on both networks
`v4.0.0-hoodi.0` does not serve mainnet ceremonies. If you operate on mainnet and on Hoodi, run two DKG nodes: `v3.1.1` for mainnet and `v4.0.0-hoodi.0` for Hoodi. On the same host, the second node also needs its own port, container name and DKG endpoint.
:::

## Errors you may see

| Message | Cause |
| --- | --- |
| `network "mainnet" is not supported by this version of ssv-dkg ...` | `v4.0.0-hoodi.0` was run for mainnet, or without `--network hoodi`. The default network is still `mainnet` |
| `wrong version: operator runs <version>` or `wrong version: remote <version> local <version>` | An operator in the ceremony runs a different `ssv-dkg` version from the initiator |
| `failed to ssz unmarshal message: probably an upgrade to latest version needed` | The initiator and an operator run different `ssv-dkg` versions |
| `message chain ID differs from the node's chain ID` | A resign or reshare message for one network reached a DKG node whose `ethEndpointURL` is on another |
| `This version of ssv-keys does not support mainnet. Use ssv-keys v2.0.0 for mainnet.` | SSV Keys `v3.0.0-hoodi.0` was asked for mainnet |
| `notRegistrable` result from `sdk.utils.validateSharesPreRegistration` | The key shares use the old layout |

## Technical details

The new layout and the content of each proof are described in [Keyshares File Structure](/developers/security/keyshares-structure).
