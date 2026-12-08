# List of modules

This is a list of all the modules the XRPL EVM node (`exrpd`) registers in its module manager, taken from [`app/app.go`](https://github.com/xrplevm/node/blob/main/app/app.go) in [xrplevm/node](https://github.com/xrplevm/node) v12.

The node builds on forks of the Cosmos SDK and Cosmos EVM (see the `replace` directives in [`go.mod`](https://github.com/xrplevm/node/blob/main/go.mod)). The links below point to the upstream module source at the versions those forks are based on.

## Custom modules

- [x/poa](./poa.md): proof-of-authority validator management. Governance adds and removes validators (`MsgAddValidator`, `MsgRemoveValidator`), and a validator can remove itself.
- [x/fastupgrade](https://github.com/xrplevm/node/tree/main/x/fastupgrade): fast-tracks single-message software upgrade proposals once the governance tally would pass, instead of waiting for the full voting period.

## Cosmos EVM modules

- [x/vm](https://github.com/cosmos/evm/tree/v0.6.0/x/vm): the Ethereum Virtual Machine. Executes Ethereum transactions and smart contracts, and serves the JSON-RPC state.
- [x/feemarket](https://github.com/cosmos/evm/tree/v0.6.0/x/feemarket): EIP-1559 style base fee for EVM transactions.
- [x/erc20](https://github.com/cosmos/evm/tree/v0.6.0/x/erc20): converts between Cosmos coins and ERC-20 tokens, so the same asset can be used from both sides.

## Cosmos SDK modules

- [x/auth](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/auth): accounts, signatures and transaction authentication.
- [x/bank](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/bank): token balances and transfers.
- [x/staking](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/staking): the validator set, used together with x/poa.
- [x/slashing](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/slashing): penalties for validator downtime and double signing.
- [x/distribution](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/distribution): distribution of fees to validators.
- [x/gov](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/gov): on-chain proposals and voting.
- [x/upgrade](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/upgrade): coordinated software upgrades.
- [x/evidence](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/evidence): handling of evidence of validator misbehavior.
- [x/consensus](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/consensus): CometBFT consensus parameters, managed by governance.
- [x/genutil](https://github.com/cosmos/cosmos-sdk/tree/v0.53.6/x/genutil): genesis file utilities and genesis transactions.

## IBC modules

- [IBC core](https://github.com/cosmos/ibc-go/tree/v10.4.0/modules/core): the Inter-Blockchain Communication protocol (clients, connections and channels).
- [IBC transfer](https://github.com/cosmos/ibc-go/tree/v10.4.0/modules/apps/transfer): ICS-20 fungible token transfers over IBC.
- [07-tendermint light client](https://github.com/cosmos/ibc-go/tree/v10.4.0/modules/light-clients/07-tendermint): verifies the state of connected CometBFT chains.
- [Rate limiting](https://github.com/cosmos/ibc-apps/tree/main/modules/rate-limiting): limits how much of an asset can move over an IBC channel in a time window.
