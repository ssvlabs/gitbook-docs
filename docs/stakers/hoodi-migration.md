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

:::caution Validators created with DKG
The steps on this page need the validator keystore. If you created your validator with DKG and don't have its keystore, you can't move it with these steps. Create a new validator instead: see [Creating a New Validator](/stakers/solo-stakers/creating-a-new-validator). Ask in [Discord](https://discord.gg/5vT22pRBrf) if you need help with your old validator.
:::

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
