# table

Pure-Crush terminal formatting (zero capabilities): aligned ASCII/box/Markdown tables, tree printer, and ANSI styling with NO_COLOR support.

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "table"
git  = "https://github.com/nixpt/table-crush"
tag  = "v0.1.0"
```

then `import table` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
