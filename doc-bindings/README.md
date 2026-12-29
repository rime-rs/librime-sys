# docs.rs bindings snapshot

This snapshot is for documentation only, on `x86_64-unknown-linux-gnu`.
It represents librime `1.19.0-xbuild.4` at
`8d8a49ca22dad0d3443a0d35a16cb2a653aa1daf`, with bindgen 0.73.2 and libclang
23.1.7. The public headers are unchanged from 1.19.0-xbuild.3; the
previous snapshot is retained. Normal builds still generate bindings from the SDK they link.

Regenerate it when updating the pinned native source or the bindgen settings.
On x86_64 Linux, use the matching built SDK and the normal build script:

```sh
# Run from the crate root. Use a fresh Cargo target directory.
out=$(mktemp -d)
env -u DOCS_RS -u BINDGEN_EXTRA_CLANG_ARGS \
    LIBRIME_SYS_SDK_DIR=/absolute/path/to/librime/dist CARGO_TARGET_DIR="$out" \
    cargo check --locked --target x86_64-unknown-linux-gnu
find "$out" -type f -path '*/build/librime-sys-xbuild*/out/bindings.rs' \
    -exec cp {} doc-bindings/x86_64-unknown-linux-gnu.rs \;
```

After fetching Cargo dependencies, verify the docs-only path without a native SDK:

```sh
DOCS_RS=1 CARGO_TARGET_DIR="$(mktemp -d)" \
    cargo doc --locked --offline --no-deps --target x86_64-unknown-linux-gnu
```
