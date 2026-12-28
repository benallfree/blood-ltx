# ltx

LTX v3 files, the format Litestream 0.5 keeps database changes in, for Blood 0.0.25: writing, reading, checking, merging and applying them to a database.

## Install

### Command line

```bash
blood pkg add github:benallfree/blood-ltx@v0.1.0 --name ltx --caps Fs
```

This adds the package to `package.blood` and records the exact commit in `package.lock`.

### By hand

Add this to `package.blood`:

```blood
deps: [
    Dep {
        name: "ltx"
        source: .Git {
            url: "https://github.com/benallfree/blood-ltx.git"
            tag: "v0.1.0"
        }
        caps: [.Fs]
    }
]
```

Then run `blood pkg lock`.

## Use

- `Encoder` writes a file page by page, in ascending order.
- `apply` writes a file's pages into a database and checks the file's checksum.
- `check` and `read_all` read a file held in memory without a database.
- `compact` makes one file from several whose transactions follow each other.
- `file_name`, `parse_name` and `hex` handle names as Litestream writes them.

`apply` writes pages before it checks the checksum, so after an error the database may be partly changed. Apply to a copy, or discard the database when it fails.

Files are written without whole-database checksums, as Litestream writes them. Files from before Litestream 0.5.1 use another page format and are refused.

```bash
blood test
```

## License

[MIT](LICENSE). `crc64.blood` and `ltx.blood` began in [blood-litestream](https://github.com/benallfree/blood-litestream), `files.blood` and its tests in a Blood port of [PocketOne](https://github.com/pocketonehq/pocketone). The layout follows github.com/superfly/ltx v0.5.3; no code was copied from it. Three of the test files were made with that library.
