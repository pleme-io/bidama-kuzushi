# bidama-kuzushi

kuzushi (崩し): breaking down — blue's core forms taken apart into A-normal form, where every call's arguments are atoms and every intermediate value is named by a `let`, plus an interpreter for the result, so a compiler pass can be checked against the tree-walker on the same program (`docs/PURE-BLUE.md` B1)

kuzushi (崩し): a blue bidama: breaking down — blue's core forms taken apart into A-normal form, where every call's arguments are atoms and every intermediate value is named by a `let`, plus an interpreter for the result, so a compiler pass can be checked against the tree-walker on the same program...

## Use

In a project's Bluefile:

```
source("bidama-kuzushi", "github:pleme-io/bidama-kuzushi", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kuzushi", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kuzushi/kuzushi.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kuzushi` with its history.
