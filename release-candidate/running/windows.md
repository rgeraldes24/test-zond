---
layout: doc
outline: deep
title: "Running on Windows"
description: "This page contains instructions for running QRL 2.0 RC1 on Windows"
---

# {{ $frontmatter.title}}

{{ $frontmatter.description}}

All commands on this page are run in Command Prompt from your QRL 2.0 directory (`qrl-rc1`), where you built `gqrl.exe` and `beacon-chain.exe` in the [Install](/release-candidate/install/windows) guide. They use Command Prompt syntax (`^` to continue a line, `set` and `%PUBLIC_IP%`), which doesn't work in PowerShell.

## Choose how to sync

For a new node, use **snap sync** in `gqrl.exe` and **checkpoint sync** in `beacon-chain.exe`. The execution client downloads a snapshot of the network state. The beacon node starts from a recent finalized checkpoint supplied by a synced RC1 beacon node you trust.

Use the base URL of a trusted RC1 Beacon API that serves the genesis state, finalized state and corresponding block in SSZ format. If you run your own source node, enable `--enable-debug-rpc-endpoints` on that node and restrict access to its API. An execution JSON-RPC URL won't work.

If you don't have a trusted RC1 beacon URL or prefer to verify the chain from genesis, download `genesis.ssz` in the next step and select **Full sync** for both clients. This takes longer.

Checkpoint sync requires a fresh beacon database. If you're restarting an existing node, keep using its original commands.

## Download the network files

Both sync methods need `genesis.json` and `config.yaml` from the [RC1 network files](https://github.com/theQRL/go-qrl-metadata/tree/main/testnet/rc1).

```cmd
curl.exe -fLO https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/genesis.json
curl.exe -fLO https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/config.yaml
```

| File | Used by | Contents |
| --- | --- | --- |
| `genesis.json` | `gqrl` | Execution layer genesis block |
| `config.yaml` | `beacon-chain`, `validator` | Consensus layer network configuration |

Check that both files are there with `dir genesis.json config.yaml`. If a download fails, `curl.exe -f` prints an error and saves no file.

::: details Full sync only — download genesis.ssz

Download the RC1 genesis state for `beacon-chain.exe` in the same directory.

```cmd
curl.exe -fLO https://raw.githubusercontent.com/theQRL/go-qrl-metadata/refs/heads/main/testnet/rc1/genesis.ssz
```

:::

## Find your public IP address

Both clients advertise your public IP address to their peers. Look it up and save it in a variable for the commands below, then print it to check:

```cmd
for /f %i in ('curl.exe -s https://checkip.amazonaws.com') do set PUBLIC_IP=%i
echo %PUBLIC_IP%
```

You can also set it by hand, for example `set PUBLIC_IP=203.0.113.10`.

::: info
Variables set with `set` only last for the current Command Prompt window. If you run `gqrl.exe` and `beacon-chain.exe` in separate windows, set `PUBLIC_IP` in each one, or replace `%PUBLIC_IP%` with your IP address.
:::

## Initialise gqrl

Before the first run, initialise the `gqrl` data directory with the RC1 genesis block:

```cmd
gqrl.exe init --datadir=gqrldata genesis.json
```

You only need to do this once. It ends with `Successfully wrote genesis state`.

## Run the Execution Engine (gqrl)

::: code-group

```cmd [Snap sync (default)]
gqrl.exe ^
  --datadir=gqrldata ^
  --networkid=32382 ^
  --syncmode=snap ^
<!--@include: ./windows-flags.txt#gqrl-->
```

```cmd [Full sync]
gqrl.exe ^
  --datadir=gqrldata ^
  --networkid=32382 ^
  --syncmode=full ^
<!--@include: ./windows-flags.txt#gqrl-->
```

:::

On its first start, `gqrl.exe` creates `jwt.hex`, the secret `beacon-chain.exe` uses to authenticate to it. Start `gqrl.exe` first, and wait until `jwt.hex` is in your `qrl-rc1` folder (about 10 seconds) before you start `beacon-chain.exe`.

## Run the Consensus Engine (Beacon Chain)

In a second Command Prompt window, return to the same directory and set `PUBLIC_IP` again.

- **Checkpoint sync** — Replace `<RC1_BEACON_URL>` with the base URL of your trusted RC1 beacon node. Qrysm also downloads the genesis state from this URL.
- **Full sync** — Select this tab if you started `gqrl.exe` in full sync mode. Check that `genesis.ssz` is in the [same directory](#download-the-network-files).

::: code-group

```cmd [Checkpoint sync (default)]
beacon-chain.exe ^
  --accept-terms-of-use ^
  --datadir=beacondata ^
  --checkpoint-sync-url="<RC1_BEACON_URL>" ^
<!--@include: ./windows-flags.txt#beacon-->
```

```cmd [Full sync]
beacon-chain.exe ^
  --accept-terms-of-use ^
  --datadir=beacondata ^
  --genesis-state=genesis.ssz ^
<!--@include: ./windows-flags.txt#beacon-->
```

:::

On the first checkpoint sync, look for `Downloaded checkpoint sync state and block.` in the beacon log. Verify the logged `block_root` for that `block_slot` against an independent, trusted RC1 source. Both clients still need to catch up. [Check their sync status](/release-candidate/usage/checking-status) before starting a validator.

::: info TIP
You might want to save these to different `.bat` files for easier reference (ie `1-gqrl.bat`, `2-beacon.bat`). At the top of each file, go to your `qrl-rc1` folder and look up your IP address. In a `.bat` file, write `%%i` where the command prompt uses `%i`:

```cmd
cd /d C:\qrl-rc1
for /f %%i in ('curl.exe -s https://checkip.amazonaws.com') do set PUBLIC_IP=%%i
```

In `2-beacon.bat`, add these lines before `beacon-chain.exe` so it waits for `gqrl.exe` to create `jwt.hex`:

```cmd
:waitjwt
if not exist jwt.hex (ping -n 3 127.0.0.1 >nul & goto waitjwt)
```
:::

## Keep the node windows running

Don't click inside the Command Prompt windows running `gqrl.exe` and `beacon-chain.exe`. A click can start a text selection (QuickEdit mode), which pauses the program as soon as it next writes to the window, and a paused `beacon-chain.exe` stops syncing. If a window's title starts with **Select**, press **Esc** to let it continue.

The most reliable way to avoid this is to send each program's output to a log file instead of the window, by adding `>> gqrl.log 2>&1` (or `>> beacon.log 2>&1`) to the end of the command's last line:

```cmd
  --http.api=qrl,net >> gqrl.log 2>&1
```

Then follow the log in another window, where clicking can't pause the node:

```cmd
powershell -Command "Get-Content gqrl.log -Wait -Tail 20"
```

You can also turn off QuickEdit: right-click the window's title bar, choose **Defaults**, and on the **Options** tab clear **QuickEdit Mode**. This applies to Command Prompt windows you open afterwards, but in testing it didn't always stay off after a restart. If Command Prompt opens in Windows Terminal (the default on recent Windows 11 versions), the title bar has no **Defaults** menu, so use log files instead.

## What to expect while syncing

When you start a new node, some messages look like problems but are normal:

| Program | Message | Why |
| --- | --- | --- |
| `gqrl.exe` | `Head block is not reachable`, `Zero trie root hash!`, `Failed to load snapshot` | Printed on the first start with a new data directory. |
| `gqrl.exe` | `No consensus updates received from a beacon client yet` | `beacon-chain.exe` isn't running yet, or hasn't connected yet. |
| `gqrl.exe` | `Forkchoice requested sync to new head`, `Looking for peers` | Normal while catching up. |
| `beacon-chain.exe` | `Could not connect to execution endpoint` … `actively refused` | `beacon-chain.exe` was started before `gqrl.exe`. It keeps retrying and connects once `gqrl.exe` is running. |
| `beacon-chain.exe` | `Waiting for enough suitable peers before syncing required=1 suitable=0` | Printed once and not updated, even after syncing starts. |
| `beacon-chain.exe` | `Execution client is not syncing`, `Beacon node is not respecting the follow distance` | Printed until `gqrl.exe` catches up. |
| `beacon-chain.exe` | `Falling back to historical headers and logs sync` | Printed after a restart while `gqrl.exe` catches up. It stops by itself. |
| `beacon-chain.exe` | `IP address is not accessible` … `13000` … `i/o timeout` | Other nodes can't connect to you, because port `13000` isn't open to incoming connections (see [Network ports](#network-ports)), for example behind a router or in a VM using NAT, such as Hyper-V's Default Switch. Your node still syncs through its outgoing connections. |

`beacon-chain.exe` also warns that no fee recipient is set and that its gRPC connection is insecure. Neither matters unless you run a [validator](/release-candidate/staking/running-validator).

If the beacon chain syncs very slowly during full sync (a few dozen slots a minute; [Checking Status](/release-candidate/usage/checking-status) shows how to see its head slot), stop both programs with **Ctrl+C**, `beacon-chain.exe` first, and start them again in the usual order to connect to a fresh set of peers. In testing, a restart took the sync from about 25 to several hundred slots a minute.

## Network ports

Your node connects out to its peers without any changes to your firewall or router. If Windows Defender Firewall asks whether to allow `gqrl.exe` or `beacon-chain.exe` to communicate on networks, choose **Allow**. To also accept incoming connections from other nodes, allow (and on a home network, forward to this machine) these ports:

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
