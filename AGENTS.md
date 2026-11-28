# Agent guide

This repository is a Cosmos SDK chain created from the Sovereign chain
constructor of the IT Kamianets Chain Framework (https://chain.itkamianets.com).
Read README.md first.

## This chain

This is the wCoin chain (binary `wcoind`, prefix `wcoin`, coin `WCOIN`/`uwcoin`),
already renamed from the Sovereign chain constructor. The product requirements and
the decisions that are still open are in PRODUCT.md: never decide them yourself
(initial supply, validators, custody, items, fees, legal questions).

## Rules

- `chain.yaml` is the source of truth. Never edit `config.yml` or
  `app/chainspec/chainspec.go` by hand; run `make spec`. Run `make site` for
  `docs/chain.json`.
- The address prefix and the coin cannot change after launch. Chain IDs carry a
  revision (`wcoin-test-1`); change it only for a new genesis.
- Parameters change through governance (`MsgUpdateParams`), never by editing
  state. Code that runs in blocks is deterministic: no system time, randomness,
  floating point or map iteration order.
- After launch, every change of state or of the module list is a software upgrade
  in `app/upgrades.go`, rehearsed with blockchain-testing before the proposal.
- Keep exactly one `package main` in the repository (`cmd/<name>d`): Ignite refuses
  to build otherwise. Tools go into the framework or the chain binary.
- Keys: a validator's consensus key runs in one place only. Mnemonics and keys
  never go into the repository, CI logs, images or apps.
- Cosmos SDK, CometBFT, Ignite and ibc-go do the hard parts; do not re-implement
  them. A module that a second chain needs moves into the framework.

## Checks before a change is done

```
make spec site && git diff --exit-code config.yml app/chainspec docs/chain.json
go vet ./... && go test ./...
make smoke-test     # needs Ignite CLI v30 and jq
```
