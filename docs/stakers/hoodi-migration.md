---
title: Hoodi Migration
sidebar_label: 'Hoodi Migration'
sidebar_position: 8
description: Checklist to move your validators to the new Hoodi SSV contract
---

# Hoodi Migration

On December 8, 2026, the Hoodi SSV Network contract was upgraded without authorization. This upgrade can't be reversed. We relaunched the Hoodi testnet on a **new contract with an empty registry**. **Mainnet is untouched and safe.**

Your validators on the old contract stop when their Operators update their nodes. To keep them active, register them again on the new contract. This page gives the steps in the correct order. Each step links to the full instructions.

:::warning Glamsterdam is active on Hoodi
The Glamsterdam fork activated on Hoodi on **December 15, 2026, at 19:12:24 UTC**. From the fork, the Operators accept only key shares in the new format. Use the tool versions on this page. Key shares from earlier versions don't work on Hoodi.
:::

:::info Web App on Hoodi
Hoodi isn't available in the Web App until the Web App supports the new key shares format. If a step on this page uses the Web App and you can't select Hoodi, try again later.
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
- [ ] If you use the SSV Keys CLI, use [`v3.0.0-hoodi.0`](https://github.com/ssvlabs/ssv-keys/releases/tag/v3.0.0-hoodi.0) and add `--network=hoodi`. Don't use `v2.0.0`: it ignores `--network` and writes the old format without an error.
- [ ] Make sure that you use the **new** Operator IDs and your current owner nonce. The nonce is `0` if you didn't register a validator on the new contract yet.

If you created your validator with DKG, you don't have a keystore to split. Open **If you created validator keys through DKG** below, and follow it in place of this step.

<details>

<summary>**If you created validator keys through DKG**</summary>

#### When you need this

Each DKG key share is bound to the Operator ID it was created for. Your Operators kept their keys but got new IDs, so:
- You can't reuse your old `keyshares.json` with the new IDs.
- `resign` isn't enough: it keeps the shares bound to the old IDs.
- A direct `reshare` from the old IDs to the new IDs fails if an Operator's key is in both sets with different IDs.

The two reshares below work when your old cluster and your new cluster each have 4 or 7 Operators. Two cases are shorter:
- Your new cluster has the same Operators as your old cluster, and each Operator has the same ID number as before: run [`resign`](/stakers/tools/ssv-dkg-client/update-owner-nonce-in-key-shares) with the owner nonce that your registration will use. Every Operator must be online.
- No Operator is in both clusters, **and** no ID number is in both sets: run one [reshare](/stakers/tools/ssv-dkg-client/change-operator-set-and-reshare-validator-key-shares) from the old IDs to the new IDs. You still need an old-ID DKG node from each old Operator, and one operators info file that you write yourself, as described below. Only in this case may one file hold old and new IDs. Your old and new clusters together must have at most 13 Operators, so a move from 7 to 7 Operators needs the two reshares. Set the owner nonce that your registration will use (`0` if you didn't register a validator on the new contract yet). Then continue with steps 3 to 5 below, with the files from this reshare.

In all other cases, run the two reshares. If an ID number belongs to an old Operator and to a different new Operator, one reshare can encrypt a key share for the wrong Operator, and the checks still pass.

One reshare can't hold more than 13 DKG nodes in total, old and new together. If your old or your new cluster has 10 or 13 Operators, ask in [Discord](https://discord.gg/5vT22pRBrf) before you start.

You keep your validator key, so you don't need a new deposit.

:::warning Use the Hoodi version of SSV DKG
Run each ceremony (`resign` or reshare) with SSV DKG [**`v4.0.0-hoodi.0`**](https://github.com/ssvlabs/ssv-dkg/releases/tag/v4.0.0-hoodi.0), on the initiator and on every DKG node: the old-ID nodes, the temporary nodes and the Operators' main nodes. In every ceremony:

- **Image:** use `ssvlabs/ssv-dkg:v4.0.0-hoodi.0` in every command, also where the linked pages show `latest`. The `latest` image is still `v3.1.1`.
- **Network:** set `network: "hoodi"` in every config file. The default is `mainnet`, and this version refuses it. Don't use `hoodi-stage`: it is a different deployment.
- **Owner signature:** generate the message with the Hoodi version and sign it for each ceremony. Two reshares need two messages and two signatures. A message or a signature from `v3.1.1` isn't valid.

**Don't register key shares from `v3.1.1`.** Such a registration uses up your nonce, but the Operators ignore it and the validator doesn't start, although the explorer shows it as registered.

If you finished your ceremonies with `v3.1.1` but didn't register before the fork, keep the `proofs.json` from your last ceremony. Run [`resign`](/stakers/tools/ssv-dkg-client/update-owner-nonce-in-key-shares) with the Hoodi version, the new Operator IDs and the owner nonce that your registration will use. Then register.
:::

#### What you need

- [ ] Your original `proofs.json` and your owner wallet.
- [ ] From each Operator that was in your old cluster: an **old-ID DKG node**. It is a second DKG node with the Operator's real key and `operatorID` set to its **old** ID. Its main DKG node stays on the new ID.
- [ ] **Four temporary DKG nodes**, from four different Operators of your new cluster. Use four, also for a cluster of 7: a reshare can't hold more than 13 nodes in total, so 7 old nodes and 7 temporary nodes fail. For each temporary node:
  - It uses a new, throwaway Operator key. Each Operator creates its own key, and nobody else may hold a copy. This key is never registered on-chain.
  - It uses a temporary Operator ID that the Operator chooses once and tells you. Make sure that all temporary IDs in your ceremony are different, and that none of them is an old or a new Operator ID of your cluster. If two Operators chose the same ID, ask one of them to change it.
- [ ] Each extra node needs its own port, data folder and HTTPS endpoint. It must be reachable by the initiator, like any [DKG node](/operators/operator-node/setup-sidecars/enabling-dkg/start-dkg-node/). The [Operator migration page](/operators/hoodi-migration) tells Operators what to set up.
- [ ] Every DKG node in a ceremony, also the main nodes, needs `ethEndpointURL` set to a Hoodi execution node. The node checks the chain ID of its execution node before each ceremony.
- [ ] **Two** operators info files. See [Operators Data](/stakers/tools/ssv-dkg-client/operators-data#provide-the-data-as-json). Write these files yourself. The SSV API and the Explorer show only the new contract, where an old ID number can belong to a different Operator or to no Operator. The temporary IDs aren't there at all. Ask each Operator for:
  - its old ID and the endpoint of its old-ID node (the public key is its real Operator key)
  - its temporary ID, the temporary public key and the endpoint of its temporary node

  The files contain:
  - for the first reshare: the old IDs (old-ID nodes) and the temporary IDs, each with its public key and endpoint
  - for the second reshare: the temporary IDs and the new IDs (main nodes)

:::danger Keep old and new IDs in separate files
The new contract numbers Operators from 1 again, so the same number can belong to two different Operators. If one file has both, the key shares can be encrypted for the wrong Operators, and the checks still pass. The only exception is the one-reshare case above, where no ID number is in both sets.
:::

:::danger Keep the temporary keys separate
Between the two reshares, the temporary nodes hold your validator's key shares. If one party holds enough temporary keys to reach the threshold (for example 3 of 4), that party can rebuild your validator key. Each temporary node must run at a different Operator, with its own key. With four temporary nodes, any three of the four temporary Operators together can rebuild the key, also for a cluster of 7. Choose the four new Operators that you trust most, and run the second reshare and the cleanup soon after the first reshare.
:::

These DKG nodes only run ceremonies. They don't perform validator duties. The slashing rule still applies: your old cluster must have stopped (step 1) before you register.

#### Steps

Run each reshare with steps 1 to 5 of [Change Operator Set](/stakers/tools/ssv-dkg-client/change-operator-set-and-reshare-validator-key-shares). Skip its step 6 every time, also for the one-reshare shortcut: don't remove anything and don't register after a reshare. You register once, at the end.

1. [ ] **Reshare from the old IDs to the temporary IDs**, with the first file and your original `proofs.json`:
   - List **all** old IDs, also those of Operators that are offline. At least a threshold of old-ID nodes must be online, for example 3 of 4.
   - All temporary nodes must be online.
   - Set nonce `0`. This reshare's nonce isn't used later.
2. [ ] **Reshare from the temporary IDs to the new IDs**, with the second file and the `proofs.json` from step 1:
   - Before you start, run `ping` with the second file. Every Operator must answer with its new ID.
   - At least a threshold of temporary nodes and all new Operators must be online.
   - Set the owner nonce that your registration will use on the new contract (`0` if you didn't register a validator there yet). If `proofs.json` has several validators, they get consecutive nonces in file order.
3. [ ] **Check the result:** the `keyshares.json` from step 2 has your validator's public key, the new Operator IDs and the nonce from step 2. Check that each new ID's public key in your second file matches that Operator's key in the [Explorer](https://explorer.ssv.network/hoodi/overview). You can also check the ceremony folder:

   ```bash
   ssv-dkg verify --ceremonyDir <ceremony folder> --validators <number of validators> \
     --withdrawAddress <withdrawal address> --owner <owner address> --nonce <nonce from step 2>
   ```

   Run it with the Hoodi version. The output must show keyshares version `v2.0.0`, network `hoodi` and SSV contract `0x80b1D93D1b27d0C2f6Bf11F8A29337537De575d2`.
4. [ ] **Register:** check again that your old validators have no successful attestations for 2-3 epochs. The old key shares stay valid after a reshare. Then continue with [4. Register your validators and fund the cluster](#4-register-your-validators-and-fund-the-cluster), with the `keyshares.json` from step 2.
5. [ ] **Clean up, after your validator attests in the new cluster:**
   - Ask each Operator to stop its temporary node and old-ID node, and to delete the temporary key, its password file and the node's data folder.
   - Keep the `proofs.json` from step 2: it replaces your original `proofs.json`. You can delete the output of step 1.

If a reshare fails with `CEREMONY_FAILED`, ask the Operator what its DKG node log says. `wrong operator ID` means that the node runs with a different ID than your file says. You can run the reshare again after you fix the cause.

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

## Still on the old contract?

If you own **every** Operator in a cluster and you kept that cluster on the old contract through the fork, see [Still on the old contract?](/operators/hoodi-migration#still-on-the-old-contract) in the Operator guide.

In all other cases, follow the checklist above.
