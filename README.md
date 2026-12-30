# TinyDB-Blood

A lightweight JSON document database written in native Blood, inspired by [TinyDB](https://github.com/msiemens/tinydb).

**Status: v0.2.0 (experimental alpha)** | Target compiler: Blood 0.0.26 | Upstream compatibility target: TinyDB 4.8.2

Designed for small local applications, embedded tools and experimentation without a separate database server or Python runtime.

## Getting started

Install Blood 0.0.26 using the compiler project's instructions, then clone and check this package:

```sh
git clone https://github.com/Jutau/tinydb-blood.git
cd tinydb-blood/native
blood check
blood test --engine native
```

The original local implementation passed 14 native tests. The published copy has not yet been independently compiled or tested. Please report reproducible compiler or runtime errors.

## Example

The following example follows the API and patterns in the embedded tests. Run it inside the native package as a test:

```blood
test "example" {
    let db = database();
    let users = empty();
    let alice = std.json.Value.parse("{\"name\":\"Alice\",\"active\":true}")?;
    let id = insert(mut users, alice);
    assert id == 1;
    assert search_eq(users, ["active"], std.json.Value.parse("true")?) == [1];
    put_table(mut db, "users", users);
    assert table(db, "users").docs.len() == 1;
}
```

Tables are detached snapshots: retrieve with `table`, modify, and write back with `put_table`. Persistence is explicit via `save`; `open` and `save` require the Blood filesystem capability.

## Available API

| Area | Functions |
| --- | --- |
| Database | database, table, put_table, drop_table, drop_tables |
| Documents | empty, insert, insert_explicit, insert_multiple, get, all, contains, replace, update, remove, truncate |
| Bulk operations | upsert, update_where, remove_where, count |
| Queries | search, search_eq, search_ne, search_exists, search_one_of, search_array_any, path_get |
| Serialization | encode, decode, load, dump |
| Persistence | open, save |

The JSON format follows TinyDB's named-table and string document-ID structure, for example:

```json
{"users":{"1":{"name":"Alice","active":true}}}
```

## Compatibility and limitations

- Core document operations and predicate queries are implemented.
- Full TinyDB query DSL, regex queries, caching, middleware and custom storage parity are not implemented.
- JSON equality follows Blood semantics; numeric representation and object key ordering can differ from Python.
- Concurrent writers are unsupported. Use a single writer and retain backups.
- Performance and memory benchmarks are pending.
- This is not a drop-in replacement for Python TinyDB or a production-ready database. Blood compiler changes may require updates.

## Repository layout

- [native/lib.blood](native/lib.blood): implementation and embedded native tests.
- [native/package.blood](native/package.blood): package manifest.
- [LICENSE](LICENSE): MIT license.

## Contributing

Early adopters and Blood developers are welcome. Please [open an issue](https://github.com/Jutau/tinydb-blood/issues) with your compiler version, operating system, minimal reproduction and expected versus actual behavior. Pull requests for compatibility tests, correctness fixes, documentation and benchmarks are welcome.

## Roadmap

1. Verify the published source on the pinned compiler.
2. Expand differential testing against TinyDB 4.8.2.
3. Improve query and storage compatibility.
4. Benchmark performance and memory consumption.
5. Prepare a stable 1.0 release only after compatibility and reliability goals are met.

## License and attribution

MIT. Inspired by and ported from [TinyDB](https://github.com/msiemens/tinydb) by Markus Siemens and its contributors. TinyDB-Blood is an independent experimental project, not an official upstream TinyDB release.
