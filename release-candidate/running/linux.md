---
layout: doc
outline: deep
title: "Running on Linux"
description: "This page contains instructions for running QRL 2.0 RC1 on Linux"
---

# {{ $frontmatter.title}}

{{ $frontmatter.description}}

All commands on this page are run from your QRL 2.0 directory (`~/qrl-rc1/`), where you copied the `gqrl` and `beacon-chain` binaries in the [Install](/release-candidate/install/linux) guide.

```bash
cd ~/qrl-rc1/
```

## Choose how to sync

For a new node, use **snap sync** in `gqrl` and **checkpoint sync** in `beacon-chain`. The execution client downloads a snapshot of the network state. The beacon node starts from a recent finalized checkpoint supplied by a synced RC1 beacon node you trust.

Use the base URL of a trusted RC1 Beacon API that serves the genesis state, finalized state and corresponding block in SSZ format. If you run your own source node, enable `--enable-debug-rpc-endpoints` on that node and restrict access to its API. An execution JSON-RPC URL won't work.

If you don't have a trusted RC1 beacon URL or prefer to verify the chain from genesis, download `genesis.ssz` in the next step and select **Full sync** for both clients. This takes longer.

Checkpoint sync requires a fresh beacon database. If you're restarting an existing node, keep using its original commands.

## Download the network files

Both sync methods need `genesis.json` and `config.yaml` from the [RC1 network files](https://github.com/theQRL/go-qrl-metadata/tree/main/testnet/rc1).

::: code-group

```bash [curl]
curl -fLO https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/genesis.json
curl -fLO https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/config.yaml
```

```bash [wget]
wget https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/genesis.json
wget https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/config.yaml
```

:::

| File | Used by | Contents |
| --- | --- | --- |
| `genesis.json` | `gqrl` | Execution layer genesis block |
| `config.yaml` | `beacon-chain`, `validator` | Consensus layer network configuration |

::: details Full sync only — download genesis.ssz

Download the RC1 genesis state for `beacon-chain` in the same directory.

::: code-group

```bash [curl]
curl -fLO https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/genesis.ssz
```

```bash [wget]
wget https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/genesis.ssz
```

:::

:::

## Find your public IP address

Both clients advertise your public IP address to their peers. Save it in a variable for the commands below:

```bash
PUBLIC_IP=$(curl -s https://checkip.amazonaws.com)
echo $PUBLIC_IP
```

::: info
Shell variables only last for the current terminal session. If you run `gqrl` and `beacon-chain` in separate terminals or `screen` sessions, set `PUBLIC_IP` in each one, or replace `$PUBLIC_IP` with your IP address.
:::

## Initialise gqrl

Before the first run, initialise the `gqrl` data directory with the RC1 genesis block:

```bash
./gqrl init --datadir=gqrldata genesis.json
```

You only need to do this once. It ends with `Successfully wrote genesis state`.

## Run the Execution Engine (gqrl)

::: code-group

```bash [Snap sync (default)]
./gqrl \
  --datadir=gqrldata \
  --networkid=32382 \
  --syncmode=snap \
<!--@include: ./unix-flags.txt#gqrl-->
```

```bash [Full sync]
./gqrl \
  --datadir=gqrldata \
  --networkid=32382 \
  --syncmode=full \
<!--@include: ./unix-flags.txt#gqrl-->
```

:::

On its first start, `gqrl` creates `jwt.hex`, the secret `beacon-chain` uses to authenticate to it. Start `gqrl` before `beacon-chain`.

## Run the Consensus Engine (Beacon Chain)

In a second terminal (or `screen` session), return to the same directory and set `PUBLIC_IP` again.

- **Checkpoint sync** — Replace `<RC1_BEACON_URL>` with the base URL of your trusted RC1 beacon node. Qrysm also downloads the genesis state from this URL.
- **Full sync** — Select this tab if you started `gqrl` in full sync mode. Check that `genesis.ssz` is in the [same directory](#download-the-network-files).

::: code-group

```bash [Checkpoint sync (default)]
./beacon-chain \
  --accept-terms-of-use \
  --datadir=beacondata \
  --checkpoint-sync-url="<RC1_BEACON_URL>" \
<!--@include: ./unix-flags.txt#beacon-->
```

```bash [Full sync]
./beacon-chain \
  --accept-terms-of-use \
  --datadir=beacondata \
  --genesis-state=genesis.ssz \
<!--@include: ./unix-flags.txt#beacon-->
```

:::

On the first checkpoint sync, look for `Downloaded checkpoint sync state and block.` in the beacon log. Verify the logged `block_root` for that `block_slot` against an independent, trusted RC1 source. Both clients still need to catch up. [Check their sync status](/release-candidate/usage/checking-status) before starting a validator.

::: info TIP
You might want to save these to different files for easier reference (ie `1-gqrl.sh`, `2-beacon.sh`)
:::

## Network ports

Your node connects out to its peers without any changes to your firewall or router. To also accept incoming connections from other nodes, allow (and on a home network, forward to this machine) these ports:

| Port | Protocol | Used by |
| --- | --- | --- |
| `30303` | TCP and UDP | `gqrl` peer-to-peer |
| `13000` | TCP | `beacon-chain` peer-to-peer |
| `12000` | UDP | `beacon-chain` peer discovery |

::: warning Keep RPC ports private
The commands above bind the JSON-RPC (`8545`) and Engine API (`8551`) ports to `127.0.0.1`, so only programs on this machine can reach them. Don't open them to the internet.
:::

## Next steps

Once your node is running, check out the [Checking Status](/release-candidate/usage/checking-status) page to verify everything is syncing correctly.
