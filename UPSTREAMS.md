# Upstream registry

## Primary (auto-mirrored daily into `upstream/kazexor/`)

- [k4z3x0r/kazexor-patches](https://github.com/k4z3x0r/kazexor-patches) (branch `main`)

## Secondary references (monitored only, not merged)

<!-- SECONDARY:START -->
| Repo | Latest commit |
|---|---|
| Nezumi-2711/morphe-patches | f15afcaf2d6e0edab9492da76c843b0859a0a785 |
| zeldrisho/morphe-patches | 7503e6fe0ae1147cbefa50466392f2f57f3c4a87 |
| mnhqngl/quang-patches | 596c0b30ec08223b4d445ecedfc8e18e080c95a2 |
| rustybrozen/anhpan-patches | 6682552142777a4ebebed26b54cfab9ccd0c3dd2 |
| ElectroHeavenVN/morphe-patches | c30a474bc9e8aa95386844b72c221685970b2eec |
| segfawlt/morphe-patches-zalo | 066754009e4ef8971b6cd2d437a26b5bdcc38499 |
<!-- SECONDARY:END -->

Reference repos: Nezumi-2711, zeldrisho, mnhqngl/quang-patches, rustybrozen/anhpan-patches, ElectroHeavenVN, segfawlt. ZaloXposed loaders (NPatch/LSPatch) are intentionally not stacked on top of bytecode patches (double-hook / crash risk). PATCoder97/morphe-zalo-tp75 is fully covered by Kazexor.

## Overlay (kept in `overlay/`, never overwritten by sync)

- NativeSignaturePatch.kt upgrade
- BlackholeAdUrlsPatch.kt

Unofficial; educational and interoperability purposes only.
