---
title: Hoodi Migration
sidebar_label: 'Hoodi Migration'
sidebar_position: 8
description: Checklist to move your validators to the new Hoodi SSV contract
---

# Hoodi Migration

On December 8, 2026, the Hoodi SSV Network contract was upgraded without authorization. This upgrade can't be reversed. We relaunched the Hoodi testnet on a **new contract with an empty registry**. **Mainnet is untouched and safe.**

Your validators on the old contract stop when their Operators update their nodes. To keep them active, register them again on the new contract. This page gives the steps in the correct order. Each step links to the full instructions.

:::danger Deadline: Glamsterdam
The Glamsterdam fork activates on Hoodi on **December 15, 2026, at 19:12 UTC**. Complete these steps before the fork.
:::

:::info Do you also run Operators?
Migrate your Operators first: follow [Hoodi Migration for Operators](/operators/hoodi-migration). Then come back to this page.
:::

:::danger Slashing risk
Never run the same validator in the old cluster and in a new cluster at the same time. Follow the steps in order, and don't skip step 1.
:::

## What changes

| | Old | New |
| --- | --- | --- |
| SSV Network | `0x58410Bef803ECd7E63B23664C586A6DB72DAf59c` | [`0x80b1D93D1b27d0C2f6Bf11F8A29337537De575d2`](https://hoodi.etherscan.io/address/0x80b1D93D1b27d0C2f6Bf11F8A29337537De575d2) |
| SSV Network Views | `0x5AdDb3f1529C5ec70D77400499eE4bbF328368fe` | [`0x1CF2b0faf2137CeEfC308D79b0f5ed5EF8025D64`](https://hoodi.etherscan.io/address/0x1CF2b0faf2137CeEfC308D79b0f5ed5EF8025D64) |
| Operator IDs | old IDs | **new** IDs. Operators register again and get new IDs |
| Owner nonce | your current nonce | starts again at **0** |

The SSV token address doesn't change. All addresses are also on the [Testnet page](/developers/testnet).

:::warning Use only official addresses
Use only the addresses on this page and in the [Testnet page](/developers/testnet). Ignore direct messages and "migration" links from other sources.
:::

## Checklist

### 1. Make sure that your old cluster has stopped

- [ ] If you own Operators in the old cluster, migrate them or stop them.
- [ ] Find each validator on a beacon chain explorer for Hoodi, for example [hoodi.beaconcha.in](https://hoodi.beaconcha.in).
- [ ] Make sure that it has **no successful attestations for 2-3 epochs**.

Don't continue until all your validators have stopped attesting.

### 2. Choose your Operators on the new contract

- [ ] Open the [Web App](https://app.ssv.network) and switch it to **Hoodi**.
- [ ] Choose your Operators. You can choose any Operators that are registered on the new contract. They don't need to be the Operators of your old cluster.

### 3. Split your keys again

You need new key shares, because the Operator IDs and your nonce changed. Use your validator keystore and its password.

- [ ] Split your keys with the new Operators. The Web App fills in your owner address and nonce for you. Follow [Split Keys](/stakers/validator-onboarding/split-keys). You can also use the [SSV Keys CLI](/stakers/tools/ssv-keys-cli) directly.
- [ ] Make sure that you use the **new** Operator IDs, and nonce `0` for your first validator.

If you created your validator with DKG, you don't have a keystore to split. Open **If you created validator keys through DKG** below, and follow it in place of this step.

<details>

<summary>**If you created validator keys through DKG**</summary>

#### Why the usual DKG flows don't work

Each DKG key share is bound to the Operator ID it was created for. Your Operators kept their keys but got new IDs, so:
- You can't reuse your old `keyshares.json` with the new IDs.
- `resign` isn't enough: it keeps the shares bound to the old IDs.
- A direct `reshare` from the old IDs to the new IDs fails, because the same Operator key is in both sets.

You can keep your validator key with **two reshares**, through temporary keys. Each reshare follows [Change Operator Set](/stakers/tools/ssv-dkg-client/change-operator-set-and-reshare-validator-key-shares).

:::danger Each Operator runs their own temporary node
Each temporary node holds a key share. If one party runs enough temporary nodes to reach the threshold (for example 3 of 4), that party can rebuild your validator key.
:::

#### What you need

- [ ] Your original `proofs.json` and your owner wallet.
- [ ] One **temporary DKG node** from each Operator of your cluster:
  - It uses a new, throwaway Operator key. This key is never registered on-chain.
  - It uses a temporary Operator ID that you choose. It must not be one of the old or new Operator IDs, for example `900001` to `900004`. Set the same ID as `operatorID` in the node's configuration.
  - The node must be reachable by the initiator, like any [DKG node](/operators/operator-node/setup-sidecars/enabling-dkg/start-dkg-node/).
- [ ] An `operators_info.json` file with all three sets: the old IDs, the temporary IDs and the new IDs, each with its public key and IP. See [Operators Data](/stakers/tools/ssv-dkg-client/operators-data#provide-the-data-as-json). The temporary IDs aren't in the SSV API, so always use this file.

#### Steps

1. [ ] **Reshare from the old IDs to the temporary IDs.** Your Operators' real DKG nodes must still run with their **old** IDs. A threshold of the old Operators is enough, for example 3 of 4. Your owner wallet signs the reshare message.
2. [ ] **Ask your Operators to switch** their real DKG nodes to their **new** IDs.
3. [ ] **Reshare from the temporary IDs to the new IDs.** Use the `proofs.json` from step 1, and the owner nonce on the new contract (`0` for your first validator). Your owner wallet signs again.
4. [ ] **Check the result:** the `keyshares.json` from step 3 has your validator's public key and the new Operator IDs.
5. [ ] **Remove the temporary material:** ask your Operators to delete their temporary keys and stop the temporary nodes. Delete the output of step 1.
6. [ ] Continue with step 4 below to register the validator, with the `keyshares.json` from step 3.

:::warning Register before the Glamsterdam fork
Key shares from SSV DKG `v3.1.1` can be registered only before the fork (**December 15, 2026, at 19:12 UTC**). After the fork, run `resign` with the Hoodi version of SSV DKG on the `proofs.json` from step 3 before you register.
:::

Ask in [Discord](https://discord.gg/5vT22pRBrf) if you need help with these steps.

</details>

### 4. Register your validators and fund the cluster

- [ ] Register your validators and deposit **Hoodi ETH** to the cluster balance. Clusters are funded with ETH, so you don't need tSSV.
  - For a few validators, follow [Onboarding a Validator](/stakers/solo-stakers/distributing-a-validator#register-the-validator).
  - For many validators, follow [Register Validators](/stakers/validator-onboarding/register-validators).
- [ ] To find how much ETH you need, see [Calculate Costs](/stakers/validator-onboarding/calculate-costs).

### 5. Set your fee recipient address

The new contract doesn't have your old settings.

- [ ] If you used a custom fee recipient address, set it again. Follow [Set Fee Recipient](/stakers/cluster-management/setting-fee-recipient-address).

### 6. Check your validators

- [ ] Make sure that your validators attest again on the beacon chain explorer.
- [ ] Do the [Post-Onboarding Checks](/stakers/validator-onboarding/post-onboarding).

Your validators now run on the new contract.

## Can't migrate before Glamsterdam?

If you own **every** Operator in a cluster, you can keep that cluster on the old contract through the fork, and migrate after it. See [Can't migrate before Glamsterdam?](/operators/hoodi-migration#cant-migrate-before-glamsterdam) in the Operator guide.

If you don't own every Operator in your cluster, this option isn't available. Migrate your validators before the fork.
