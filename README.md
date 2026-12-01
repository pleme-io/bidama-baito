# bidama-baito

baito (バイト): bytes — integers at a declared width and order, and record layouts placed as a C struct, read and written both ways, so a kernel struct, an ELF header, a BPF map value and a wire message are each declared once

baito (バイト): a blue bidama: bytes — integers at a declared width and order, and record layouts placed as a C struct, read and written both ways, so a kernel struct, an ELF header, a BPF map value and a wire message are each declared once

## Use

In a project's Bluefile:

```
source("bidama-baito", "github:pleme-io/bidama-baito", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("baito", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/baito/baito.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/baito` with its history.
