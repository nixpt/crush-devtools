# crush-devtools

Meta-package (like Debian's build-essential): one capsule that names a set of libraries.
Members: crush-test, diff and snapshot (snapshot needs the fs sandbox: fs.exists/read/write/mkdir/rm).

Its `capsule.toml` lists them as `[[dependencies]]` and its entry imports each, so
`crush-pkg check` here compiles all of them together (zero capabilities for essentials).

## Limitation (crush-pkg today)

crush-pkg does not resolve a dependency's own dependencies. An app that depends only on
`crush-devtools` does NOT get the members; it must list the members itself. Until crush-pkg gains
transitive resolution, or a registry expands a bundle into direct dependencies
(`crush-pkg add crush-devtools`), treat this as the canonical member list plus a compile check.
Path dependencies assume the sibling layout (`../x-crush`).

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
