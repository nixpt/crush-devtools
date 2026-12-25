# crush-devtools

Meta-package (like Debian's build-essential): one capsule that names a set of libraries.
Members: crush-test, diff and snapshot (snapshot needs the fs sandbox: fs.exists/read/write/mkdir/rm; crush-test needs io.print, sys.exit and time.now_ms).

Its `capsule.toml` lists them as `[[dependencies]]` and its entry imports each, so
`crush-pkg check` here compiles all of them together.

## Use

`crush-devtools` is a list of capsules that belong together. crush-pkg does not follow dependencies
of dependencies yet (see its MANIFEST.md), so a dependency on `crush-devtools` alone will not pull its
members in. Copy the members you want into your own `capsule.toml`:

```toml
[[dependencies]]
name = "crush-test"
git  = "https://github.com/nixpt/crush-test"
tag  = "v0.1.2"

[[dependencies]]
name = "diff"
git  = "https://github.com/nixpt/diff-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "snapshot"
git  = "https://github.com/nixpt/snapshot-crush"
tag  = "v0.1.0"
```

then `import` each by name (`-` becomes `_`: `import crush_test`). Every member is also a
standalone capsule in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
