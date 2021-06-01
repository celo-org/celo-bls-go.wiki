For an x86 darwin target:

- Point celo-bls-snark-rs submodule to your commit
- cd submodule, `cargo build --release --target x86_64-apple-darwin`
- `cp target/x86_64-apple-darwin/*.a libs/x86_64-apple-darwin/`
- Point go.mod in `celo-blockchain` to the local `celo-bls-go` directory with a [replace](https://golang.org/ref/mod#go-mod-file-replace) statement

