# Overview

This repository contains solana-conformance test vectors.
Each file is one Protobuf serialized fixture: an input and its expected result.

- `stable/` holds the vectors that Agave `master` and Firedancer `main` must both pass.
- Both teams approve every change to `stable/`. Each change creates a new protocol version, tagged `solana-1`, `solana-2` and so on.
- Everything else goes in `edge/`. Nothing there has to pass, so it blocks nobody.

# Layout

Everything lives on the `main` branch, apart from point releases.

```
stable/<harness>/           vectors both dev branches must pass
edge/<feature>/<harness>/   vectors for a feature, until both dev branches pass them
edge/new/<harness>/         new vectors that do not belong to a feature
```

`<feature>` is the feature's name. It is only a label. Each vector says which features it turns on.

`<harness>` is one of the folders below. Its vectors are the `.fix` files under `<harness>/fixtures/`.

| Harness            | Type                                            |
|--------------------|-------------------------------------------------|
| `block`            | `org.solana.sealevel.v1.BlockFixture`           |
| `cost`             | `org.solana.sealevel.v1.CostFixture`            |
| `elf_loader`       | `org.solana.sealevel.v1.ELFLoaderFixture`       |
| `gossip`           | `org.solana.sealevel.v1.GossipFixture`          |
| `instr`            | `org.solana.sealevel.v1.InstrFixture`           |
| `shred`            | `org.solana.sealevel.v1.ShredParseFixture`      |
| `syscall`          | `org.solana.sealevel.v1.SyscallFixture`         |
| `txn`              | `org.solana.sealevel.v1.TxnFixture`             |
| `vm_serialization` | `org.solana.sealevel.v1.VMSerializationFixture` |

# Words used here

| Word | Meaning |
|---|---|
| Vector | One fixture file: an input and its expected result. |
| Pass | A client's result for a vector matches the expected result exactly, error codes included. |
| Dev branch | Agave `master` or Firedancer `main`. |
| Pin | The test-vectors commit that a client branch tests against. |
| Protocol version | The contents of `stable/` at one tag. The tags are `solana-1`, `solana-2` and so on. |
| Point release | A protocol version made for a release branch. `solana-5.1` is `solana-5` plus one backported change. |
| Active feature | A feature that is activated on mainnet. |
| Rekey | A feature gets a new ID. This can happen until the feature is active. Vectors that turn the feature on must then be regenerated. |
| Cleanup | A team deletes a feature gate from its client. The client can then only run with the feature on. Teams only do this once the feature is active. |
| Breaking change | A change to a client that alters the expected result of a vector in `stable/`. |

# Rules

1. Both dev branches must pass every vector in `stable/` at their pin.
2. `stable/` only changes through a pull request that both teams approve.
3. Before approving, each team runs the change against its own dev branch. test-vectors CI does not run either client.
4. Every merge that changes `stable/` creates the next protocol version and gets the next tag.
5. Nothing in `edge/` has to pass. Each team chooses which `edge/` directories its client runs.
6. Pull requests that only touch `edge/` notify both teams, but do not need the other team's approval.

A pin is on the newest protocol version tag at or before it. So a team can create a release branch on any day and know which protocol version it is on.

# What to do when

New vectors start in `edge/`. A changed vector stays in the folder it is already in, `stable/` included.

A vector can move to `stable/` once both dev branches pass it. Either team can open the pull request that moves it.

The move is a change to `stable/`. Both teams approve it, and it creates the next protocol version. The files go from `edge/<feature>/<harness>/` or `edge/new/<harness>/` to `stable/<harness>/`.

If the clients disagree on a vector in `edge/`, the teams work out which one is right. The vector stays in `edge/` until both pass.

## You add a vector that does not belong to a feature

- Add it to `edge/new/`.
- The next change to `stable/` moves in the `edge/new/` vectors that are ready. The rest stay.
- If a vector exposes a bug in a client that is live on mainnet, hold it back until the fix has shipped.

## You add a feature

- Add its vectors to `edge/<feature>/`. Each vector turns on that feature.
- Once both dev branches have the feature and pass its vectors, the vectors can move to `stable/`.
- The feature does not have to be active first.

## A feature is rekeyed

- Regenerate every vector that turns the feature on, using the new ID.
- If any of those vectors are in `stable/`, handle it the same way as a breaking change.
- If they are all in `edge/`, the pull request notifies both teams but does not need the other team's approval.

## You delete a feature gate (cleanup)

- Open a test-vectors pull request that turns the feature on in every vector and regenerates the expected results.
- This changes `stable/`, so both teams approve it and it creates the next protocol version.
- The other client should pass without code changes. If it does not, the feature has a bug.
- After it merges, delete the gate and move your pin.

## You make a breaking change, such as a changed error code

- Open a test-vectors pull request and a pull request in your own repository.
- The test-vectors pull request changes the affected vectors where they are, in `stable/`. Nothing is copied to `edge/`.
- The other team prepares the matching change in its repository.
- Before approving, each team runs the test-vectors pull request against its dev branch with its own change applied. Without that change, the dev branch fails the changed vectors.
- When both are ready, the test-vectors pull request merges first. Each client pull request then moves its pin to the new protocol version and merges.

## You create a release branch

- The release branch keeps the pin of the dev branch it came from.
- At that point it must pass `stable/`. It must also pass `edge/<feature>/` for each feature it ships.
- It does not have to pass later protocol versions. So the Agave and Firedancer releases on mainnet can be on different protocol versions.

## You backport to a release branch

- If the backport needs a newer vector, move the release branch's pin to the newer protocol version.
- If the release branch cannot pass that version, create a point release and move the pin to it. This happens when, for example, the newer version has vectors for a feature the release branch does not have.
- A point release lives on its own test-vectors branch, because `main` has moved on.

# Known cost

A breaking change blocks the team that makes it until the other team is ready. There is no deadline. The teams sort out delays directly.

# Not decided yet

- How GitHub enforces "both teams approve".
- Who creates the protocol version tag, and whether it is automatic.

# Fixture diffs

`.fix` files are binary protobufs. To render them as text in `git diff`, `git show` and `git log -p`, run this once per clone (needs `protoc`, e.g. `apt install protobuf-compiler`):

```sh
scripts/setup-fix-diff.sh
```

Pull requests that change fixtures get the same decoded diff as a comment. Decoding uses the protosol release pinned in `scripts/PROTOSOL_VERSION`; bump it when regenerating fixtures for a new protosol version.

# External links

[solfuzz](https://github.com/firedancer-io/solfuzz)
