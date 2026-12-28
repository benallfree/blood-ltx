# ltx

LTX v3 files, the format Litestream 0.5 keeps database changes in, for Blood 0.0.25: writing, reading, checking, merging and applying them to a database.

```blood
Dep { name: "ltx", source: .Git { url: "file:///Volumes/Code/repos/blood-ltx", rev: "COMMIT" }, caps: [.Fs] }
```

- `Encoder` writes a file page by page, in ascending order.
- `apply` writes a file's pages into a database and checks the file's checksum.
- `check` and `read_all` read a file held in memory without a database.
- `compact` makes one file from several whose transactions follow each other.
- `file_name`, `parse_name` and `hex` handle names as Litestream writes them.

Files are written without whole-database checksums, as Litestream writes them. Files from before Litestream 0.5.1 use another page format and are refused.

```bash
blood test
```

`crc64.blood` and `ltx.blood` come from Blitestream, `files.blood` and its tests from BloodBase. The layout follows github.com/superfly/ltx v0.5.3; no code was copied from it. Three of the test files were made with that library.
