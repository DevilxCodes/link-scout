# linkscout

Find broken links in your Markdown docs before your users do.

## Install

```sh
cargo install --path .
```

## Use

```sh
linkscout            # check the current folder
linkscout docs/      # check one folder or file
linkscout --offline  # local files only
```

Exit code: `0` all good, `1` broken links, `2` usage or read error.

## Limitations

- `#heading` anchors are not verified.
- Web links are checked one at a time.
- Links starting with `/` are read as filesystem paths.
- Raw HTML links are ignored.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under [MIT](LICENSE).
