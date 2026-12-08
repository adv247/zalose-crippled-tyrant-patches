# Overlay patches

Custom patches layered on top of the mirrored upstream (`upstream/kazexor/`). The sync workflow never touches this folder.

## NativeSignaturePatch.kt (upgrade)

Scan AArch64 `ADRP+ADD` references to locate the anti-tamper `System.exit` call in `libnative_utils.so` and replace it with `RET` (`0xd65f03c0`). If the pattern is absent in a newer build, skip silently without failing the patch run.

## BlackholeAdUrlsPatch.kt (new)

Use Morphe 2.7.0 `replaceStrings` to redirect ad/telemetry domains to `http://127.0.0.1:9/`. Chat, call and media endpoints stay untouched.

Status: source files not yet added. Place them in `overlay/src/` and wire into the build.
