# gen-registry

The official Function registry for [gen](https://github.com/chigichan24/gen),
the phone OS that generates what it needs when you need it.

When gen meets a Function it does not have, it can ask a registry before
generating one. This is gen's own registry: signed bundles of Functions
that a device generated or a person wrote, each one checked by Lean before
it gets here and again on every device that pulls it.

You never need it. gen works without any registry, and the user can answer
"Build it here" or "Never use registries" on gen's own screen. Running your
own registry is just as valid: it is a directory of static files.

The format, the checks and the tools are in gen's
[docs/registry.md](https://github.com/chigichan24/gen/blob/main/docs/registry.md).

## What is here

```text
index.json               which bundles exist, newest first, and collections
functions/<digest>.json  one signed bundle (gen-function/1) each
```

Collections group Functions by what they are about (`camera`, `money`, ...)
and name the device Functions they expect (`needs`). The grouping lives
only here; gen itself has no notion of it.

## Rules for this registry

- **Proof-carrying Cells only.** Every bundle carries a Lean proof that
  its program meets its spec. Its language has no system calls, so the
  proof is also the evidence that it can do nothing but compute.
- **Checked on every push.** CI runs
  `tools/registry.py verify . --proved-only` from gen: digest and Ed25519
  signature of every bundle, then Lean on every proof, that the proved
  program compiles to exactly the bundle's code, and that Lean's value is
  each example's result.
- **Checked again on the device.** gen re-runs Lean and the examples before
  it keeps a pulled Function, and shows the publisher on its own screen
  first.
- **Signing keys never enter this repository.** The publisher key lives on
  the publisher's machine (`~/.config/gen/publisher.key`).

## Using it

```sh
# in a gen checkout
tools/qemu.py --model fake --registry https://raw.githubusercontent.com/chigichan24/gen-registry/main \
    --type "split the bill" --wait 30
tools/registry.py list https://raw.githubusercontent.com/chigichan24/gen-registry/main
```

## Publishing

```sh
tools/registry.py keygen        # once
tools/registry.py publish --store tmp/gen.img --id 'money#split' \
    --to ../gen-registry --publisher gen --proved-only
tools/registry.py verify ../gen-registry --proved-only
```

Then open a pull request here with the new `functions/<digest>.json` and
`index.json`.

## License

Apache-2.0, like gen.
