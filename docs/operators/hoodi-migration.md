---
title: Hoodi Migration
sidebar_label: 'Hoodi Migration'
sidebar_position: 11
description: Checklist to move your Operator to the new Hoodi SSV contract
---

# Hoodi Migration

On December 8, 2026, the Hoodi SSV Network contract was upgraded without authorization. This upgrade can't be reversed. We relaunched the Hoodi testnet on a **new contract with an empty registry**. **Mainnet is untouched and safe.**

Every Operator on Hoodi must register again on the new contract and update the node. This page gives the steps in the correct order. Each step links to the full instructions.

:::warning Glamsterdam is active on Hoodi
The Glamsterdam fork activated on Hoodi on **December 15, 2026, at 19:12:24 UTC**. If you didn't migrate your Operator yet, complete these steps now.
:::

:::info Web App on Hoodi
Hoodi isn't available in the Web App until the Web App supports the new key shares format. If a step on this page uses the Web App and you can't select Hoodi, try again later.
:::

:::info Do you also run validators?
Complete this page first. Then follow [Hoodi Migration for Stakers](/stakers/hoodi-migration) to move your validators. Your validators need Operators that already run on the new contract.
:::

## What changes

| | Old | New |
| --- | --- | --- |
| SSV Network | `0x58410Bef803ECd7E63B23664C586A6DB72DAf59c` | [`0x80b1D93D1b27d0C2f6Bf11F8A29337537De575d2`](https://hoodi.etherscan.io/address/0x80b1D93D1b27d0C2f6Bf11F8A29337537De575d2) |
| SSV Network Views | `0x5AdDb3f1529C5ec70D77400499eE4bbF328368fe` | [`0x1CF2b0faf2137CeEfC308D79b0f5ed5EF8025D64`](https://hoodi.etherscan.io/address/0x1CF2b0faf2137CeEfC308D79b0f5ed5EF8025D64) |
| SSV Node version | `v3.0.0-unstable.0` or earlier | [`v3.0.0-unstable.1`](https://github.com/ssvlabs/ssv/releases/tag/v3.0.0-unstable.1) or later |
| Operator ID | your current ID | a **new** ID, given at registration |

The SSV token address doesn't change. All addresses are also on the [Testnet page](/developers/testnet).

:::warning Use only official addresses
Use only the addresses on this page and in the [Testnet page](/developers/testnet). Ignore direct messages and "migration" links from other sources.
:::

## Checklist

### 1. Keep your Operator keys

You use the **same Operator key** on the new contract. Don't generate a new key.

- [ ] Find your Operator public key, private key file and password file. See [Node Migration](/operators/operator-node/maintenance/node-migration#operator-keys) for where they are.
- [ ] Make a backup of them before you continue.

### 2. Register your Operator again

- [ ] Open the [Web App](https://app.ssv.network) and switch it to **Hoodi**.
- [ ] Register your Operator with the **same public key**. Follow [Registering an Operator](/operators/operator-management/registration).
- [ ] Write down your **new Operator ID**. You need it in the next steps.

### 3. Set up your Operator again

The new contract doesn't have your old settings. Set them again on the new Operator:

- [ ] Set your metadata (name, logo, DKG endpoint, and the other fields). Follow [Setting Operator Metadata](/operators/operator-management/setting-operator-metadata).
- [ ] If your Operator was private, configure it again. Follow [Configuring a Permissioned Operator](/operators/operator-management/configuring-a-permissioned-operator).

### 4. Update your SSV Node

- [ ] Stop your node.
- [ ] Update the image to **`v3.0.0-unstable.1`**. Follow [How do I update my node?](/operators/operator-node/maintenance/troubleshooting#faq) and use this version in place of `latest`.
- [ ] Start your node.
- [ ] Check the logs for errors while the node syncs the new contract.

You don't need to delete the node database. At the first start, the node removes the old Hoodi registry and syncs the new one. It keeps your slashing protection data.

:::note Custom network configuration
The node removes the old registry automatically only if you use `NETWORK=hoodi`. If you use a custom network configuration, copy the new Hoodi values from the [release notes](https://github.com/ssvlabs/ssv/releases/tag/v3.0.0-unstable.1).
:::

### 5. Update your DKG node (if you run one)

- [ ] Update the image to [`ssvlabs/ssv-dkg:v4.0.0-hoodi.0`](https://github.com/ssvlabs/ssv-dkg/releases/tag/v4.0.0-hoodi.0). The `latest` image is still `v3.1.1`, and ceremonies between different versions fail.
- [ ] Set `operatorID` to your **new Operator ID** in the DKG node configuration. See [Start DKG Node](/operators/operator-node/setup-sidecars/enabling-dkg/start-dkg-node/).
- [ ] Set `ethEndpointURL` to a Hoodi execution node. The default is `http://127.0.0.1:8545`. The DKG node checks the chain ID of this node before each `resign` and reshare.
- [ ] Restart the DKG node.
- [ ] Make sure that the DKG endpoint is in your new Operator's metadata (step 3). Then [test the setup](/operators/operator-node/setup-sidecars/enabling-dkg/final-steps#test-the-setup).

<details>

<summary>**If a DKG staker asks you for help**</summary>

A staker whose validator was created with DKG can move it to the new contract with reshares. See [If you created validator keys through DKG](/stakers/hoodi-migration#3-split-your-keys-again). For that, the staker may ask you to run extra DKG nodes for a short time, next to your main DKG node:

- **An old-ID DKG node**, if you were in the staker's old cluster: your real Operator key, with `operatorID` set to your **old** Operator ID. Your main DKG node stays on the new ID.
- **A temporary DKG node**, if the staker asks you for one: a new, throwaway Operator key that you create yourself. A staker needs four temporary nodes, from four different Operators of the new cluster. Don't register this key, and don't give a copy to anyone. Choose one temporary ID, outside the range of real Operator IDs (for example `900000` plus your new Operator ID), and give the same ID to every staker you help.

Each extra node needs its own port, data folder and HTTPS endpoint, and `ethEndpointURL` set to a Hoodi execution node. All your DKG nodes must run the Hoodi version of SSV DKG (`v4.0.0-hoodi.0`), like the staker. See [Start DKG Node](/operators/operator-node/setup-sidecars/enabling-dkg/start-dkg-node/).

When the validators of all the stakers you help attest in their new clusters, stop the extra nodes. Delete the temporary key, its password file and the temporary node's data folder.

</details>

### 6. Check your Operator

- [ ] Find your new Operator ID in the [Web App](https://app.ssv.network) or the [Explorer](https://explorer.ssv.network/hoodi/operators), on Hoodi.
- [ ] Check the health of your node. See [Monitoring](/operators/operator-node/monitoring/).

Your Operator is now ready on the new contract. Stakers can select it when they register their validators again.

## Still on the old contract?

If you own **every** Operator in a cluster and you kept all its nodes on **`v3.0.0-unstable.0`**, that cluster is still on the old contract.

The old contract doesn't receive updates, so you must migrate: stop the old cluster first, then follow this page and [Hoodi Migration for Stakers](/stakers/hoodi-migration).

:::danger Slashing risk
Never run the same validator in the old cluster and in a new cluster at the same time.
:::
