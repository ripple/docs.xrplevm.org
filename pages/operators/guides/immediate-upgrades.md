# Immediate upgrades

Starting with `v12.0.0`, an eligible upgrade proposal can take effect minutes after enough validators approve it, instead of waiting for the voting period to end. The feature is implemented by the `x/fastupgrade` module, so commands, events and logs use the name `fastupgrade`.

{% admonition type="info" name="Availability" %}
`v12.0.0` is not released yet. This page describes the `v12` code on the `main` branch of [xrplevm/node](https://github.com/xrplevm/node/tree/main/x/fastupgrade) as of December 2026, plus two planned changes that are not in the code yet: the 325-block timelock, and release candidates allowed on Testnet and Devnet. Details can change before the release. Until a network runs `v12.0.0`, all of its upgrades use regular or expedited governance.
{% /admonition %}

## How they compare

All three types are governance proposals with an upgrade plan, and all of them stop the chain at one block height until nodes run the new binary. The difference is when the vote ends and who sets the height.

|                       | Regular                                 | Expedited                             | Immediate                                                                                 |
| --------------------- | --------------------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------- |
| Vote ends             | After 14 days                           | After 1 day                           | As soon as the timelock ends, if the proposal still passes                                |
| Upgrade height        | Fixed in the proposal                   | Fixed in the proposal                 | Set by the chain: 325 blocks (about 30 minutes) after the timer starts                    |
| Yes votes needed      | More than 66.7% of non-abstaining votes | More than 80% of non-abstaining votes | Same as the proposal's own type, regular or expedited                                     |
| Who can propose       | Any account that pays the deposit       | Any account that pays the deposit     | Only accounts in the module's `proposers` list                                            |
| Which versions        | Any                                     | Any                                   | Same major version only, such as `v12.0.0` to `v12.1.0`                                   |
| How to get the binary | Stage it before the upgrade height      | Stage it before the upgrade height    | **Turn on auto-download in Cosmovisor**, or stage it as soon as the proposal is published |

Periods and thresholds are the Mainnet and Testnet values. All types also need a 66.7% quorum, and fail if more than 33.4% of the votes are `no-with-veto`.

An immediate upgrade is not a separate proposal type. It is a regular or expedited proposal that meets the [eligibility rules](#which-proposals-are-eligible), and the chain fast-tracks it automatically. If the fast path does not complete, the same proposal continues with its normal deadline and original height.

## How it works

1. An account in `proposers` submits a software upgrade proposal. Its plan height is set after the voting deadline, as usual, and is only used if the fast path does not complete.
2. Validators check that Cosmovisor can get the new binary, then vote.
3. Every 50 blocks (about 5 minutes), the chain checks whether an eligible proposal would pass if the vote ended now. If so, it starts a timer and announces the upgrade height `H`, 325 blocks later.
4. Until block `H-1`, validators can still change their vote.
5. At block `H-1`, the chain repeats every check. If they pass, it changes the plan height to `H`, ends the vote and executes the proposal in that block.
6. At height `H`, nodes stop for the upgrade. Cosmovisor switches to the new binary, downloading it first if it is not staged and auto-download is on, and restarts the node.

If a check fails at `H-1`, the timer is dropped and regular governance decides. If another proposal ends in block `H-1`, `H` moves 10 blocks later and the check runs again.

{% admonition type="warning" name="The upgrade can start before you vote" %}
The timer starts when the proposal would pass, not when everyone has voted. A regular proposal needs a 66.7% quorum and more than 66.7% of the non-abstaining votes, so `yes` votes from about 44.5% of the total voting power can be enough, or less if some validators abstain. With 15 validators of equal power, 8 `yes` and 3 `no` votes pass.

The chain needs more than two thirds of the voting power on the new binary to continue after `H`. If validators that have not voted yet have no binary and no auto-download, their nodes stay down and the whole chain can stop.
{% /admonition %}

## Which proposals are eligible

A proposal can use the fast path only if:

- its proposer is in the `proposers` list
- it contains exactly one message, a `MsgSoftwareUpgrade`
- its plan name has the form `vMAJOR.MINOR.PATCH`, with the same major version as the last completed upgrade and a later minor or patch version
- its original plan height is not earlier than `H-1`
- no other upgrade plan is scheduled

Major upgrades, such as `v12` to `v13`, always use regular or expedited governance. So does the upgrade to `v12.0.0` itself, because the module does not exist before it. See [Upgrading to v12](./upgrading-your-node.md#upgrading-to-v12).

Release candidates (such as `v12.1.0-rc.1`) are eligible only where `allow_prereleases` is `true`. It will be `true` on Testnet and Devnet, to test upgrades there, and `false` on Mainnet.

## What validators must do

Validators must run [Cosmovisor](./upgrading-your-node.md#automated-upgrades-with-cosmovisor) for immediate upgrades to work safely.

{% admonition type="info" name="XRPL EVM Cosmovisor" %}
An XRPL EVM version of Cosmovisor is being tested in [xrplevm/xrplevm-cosmovisor](https://github.com/xrplevm/xrplevm-cosmovisor). It has no release yet. Once it is released, it will be the version to use on the XRPL EVM.

The main difference is that it can wait for a binary that is published after the chain stops. For a critical security upgrade, the binary can then stay private until Mainnet has halted, so nobody can reverse engineer the fix and exploit the issue while the chain is running. You cannot stage the binary in advance for those upgrades.
{% /admonition %}

### 1) Configure Cosmovisor once

Recommended settings for validators:

```bash
DAEMON_RESTART_AFTER_UPGRADE=true
DAEMON_ALLOW_DOWNLOAD_BINARIES=true
UNSAFE_SKIP_BACKUP=true
```

Set them in your Cosmovisor service and restart it once, before any upgrade is in progress.

**Auto-download.** With `DAEMON_ALLOW_DOWNLOAD_BINARIES=true`, Cosmovisor downloads the binary from the URL in the upgrade plan if it is not staged when the node stops at `H`. It is not mandatory, but without it your node stays down if the upgrade starts before you stage the binary.

- The user that runs Cosmovisor needs write access to `cosmovisor/upgrades`, and the host needs access to the download URL.
- Do not create an empty `cosmovisor/upgrades/<plan-name>` folder. Cosmovisor does not download the binary if the folder already exists.
- Cosmovisor verifies the checksum only if the URL in the plan includes one. `DAEMON_DOWNLOAD_MUST_HAVE_CHECKSUM=true` rejects plans without checksums. The latest `v11` upgrade plans did not include them, so that setting would have blocked the download.

**Backups.** With `UNSAFE_SKIP_BACKUP=false`, Cosmovisor copies the full `data/` directory before it switches, and your validator stays offline until the copy finishes. The time depends on the filesystem: in internal benchmarks, about 5 seconds on btrfs, while ext4 can take around 15 minutes. Skip the backup on validators unless you have measured that yours is very fast, and take backups on RPC or full nodes instead. Without a backup, you cannot roll back from a local copy of the data.

### 2) Check the proposal and stage the binary

If you can act in time, also stage the binary yourself. Cosmovisor uses a staged binary and does not download it again, so the upgrade does not depend on the download at height `H`. If you rely on auto-download, check that the plan has a correct URL for your platform before you vote.

Read the plan name and the binary URLs from the proposal:

```bash
exrpd query gov proposal <proposal-id> -o json | jq '.proposal.messages'
```

Download the release and verify its checksum, without replacing the binary that is running:

```bash
TARGET_TAG=<target-tag>
ARCH=amd64 # or arm64
ASSET="node_${TARGET_TAG#v}_Linux_${ARCH}.tar.gz"
cd "$(mktemp -d)"
wget "https://github.com/xrplevm/node/releases/download/${TARGET_TAG}/${ASSET}"
wget "https://github.com/xrplevm/node/releases/download/${TARGET_TAG}/checksums.txt"
sha256sum -c checksums.txt --ignore-missing
tar -xzf "${ASSET}"
bin/exrpd version
```

If the checksum and version are correct, copy the binary to the folder named after the plan. This example uses the service user and paths from [Installing the Node](../getting-started/installing-the-node.md):

```bash
UPGRADE_NAME=<plan-name> # for example v12.1.0
DAEMON_HOME=/var/lib/exrpd/.exrpd
sudo mkdir -p "$DAEMON_HOME/cosmovisor/upgrades/$UPGRADE_NAME/bin"
sudo install -m755 bin/exrpd "$DAEMON_HOME/cosmovisor/upgrades/$UPGRADE_NAME/bin/exrpd"
sudo chown -R exrpd:exrpd "$DAEMON_HOME/cosmovisor/upgrades"
```

Do not stop the node or change the `current` link. Cosmovisor switches at the upgrade height. Apply any configuration change from the release notes that is safe with the running version before you vote.

### 3) Vote

```bash
exrpd tx gov vote <proposal-id> yes --from <key_name> --chain-id <chain-id> --gas auto --gas-adjustment 1.5 --gas-prices 571000000axrp
```

If you find a problem after the timer starts, vote again with `no` before block `H-1`. This stops the fast path only if the proposal no longer passes with your new vote. Tell the other validators right away.

### 4) Watch the timer and the upgrade

```bash
exrpd query fastupgrade timer -o json
```

The result is `{}` when no timer is running. Otherwise it shows the proposal and the upgrade height:

```json
{ "timer": { "proposal_id": "<proposal-id>", "upgrade_height": "<H>" } }
```

After height `H`, follow the [post-upgrade validation](./upgrading-your-node.md#7-post-upgrade-validation) steps.

## Other nodes and setups

RPC, archive and other non-validator nodes stop at `H` too, and they may get only about 30 minutes of notice after the timer starts. Run them with Cosmovisor and auto-download too. These nodes are the right place for backups, so keep `UNSAFE_SKIP_BACKUP=false` on the ones you use for that, and make sure that the disk has room for the copy.

With plain `systemctl` or Docker, the node stops at `H` and stays down until you install the new version. Prepare the binary or image in advance, watch the timer, and follow the [stack-specific commands](./upgrading-your-node.md#stack-specific-upgrade-commands) once the node stops at `H`. Do not start the new version before that height.

## Monitoring

Alert on new upgrade proposals and on the timer. The timer is also available over REST, on nodes with the API enabled:

```bash
curl -s http://localhost:1317/xrplevm/fastupgrade/timer
```

The module emits these events at the end of a block:

| Event                     | Meaning                                                                                             |
| ------------------------- | --------------------------------------------------------------------------------------------------- |
| `fastupgrade_started`     | The timer started. `upgrade_height` is `H`.                                                         |
| `fastupgrade_postponed`   | Another proposal ended in block `H-1`. `upgrade_height` is the new `H`.                             |
| `fastupgrade_dropped`     | The timer ended without an upgrade. `reason` says why, and regular governance decides the proposal. |
| `fastupgrade_early_close` | The vote closed at `H-1`. The upgrade runs in the next block.                                       |

Common `reason` values are `gov_tally_rejected` (the proposal no longer passes), `natural_deadline` (the voting period ended first), `not_eligible`, `plan_pending` (another upgrade is scheduled) and `not_voting` (for example, the proposal was cancelled). The [module README](https://github.com/xrplevm/node/blob/main/x/fastupgrade/README.md) lists all of them.

After a dropped timer, a new one can start at a later check if the proposal is still in its voting period and passes again. If you staged the binary, keep it until the proposal is closed.

## Parameters

```bash
exrpd query fastupgrade params -o json
```

The `v12.0.0` upgrade will set these values:

| Parameter              | Value                                            | Meaning                                                        |
| ---------------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| `enabled`              | `true`                                           | Turns the fast path on or off.                                 |
| `timelock_blocks`      | `325`                                            | Blocks between the timer start and the upgrade height.         |
| `poll_interval_blocks` | `50`                                             | How often the chain checks proposals when no timer is running. |
| `postpone_blocks`      | `10`                                             | How far `H` moves if another proposal ends in block `H-1`.     |
| `proposers`            | `ethm1z4f0lx5t3mwxq9799nlefpz7v0s0t0eed7w3w8`    | Accounts whose proposals can use the fast path.                |
| `allow_prereleases`    | `false` on Mainnet, `true` on Testnet and Devnet | Accepts release candidate plan names.                          |

The CLI leaves out fields that are `false`. Only governance can change the parameters, with a `/fastupgrade.MsgUpdateParams` proposal. That message replaces all the values, so include the ones you want to keep.
