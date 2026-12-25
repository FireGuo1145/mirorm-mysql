# mirorm-mysql

**100% Pure-Mirelia, zero-libc** MySQL Client/Server Wire Protocol v10 driver for [MirORM](https://github.com/FireGuo1145/mirorm) over `std/net` TCP.

## Features

- **Zero C / Zero libc**: Pure Mirelia implementation of MySQL v10 packet framing, handshake, and text resultsets.
- **Authentication**: Supports both `caching_sha2_password` (MySQL 8.0+ default, via `std/crypto` SHA-256) and `mysql_native_password` (built-in pure-Mirelia SHA-1), plus `AuthSwitchRequest`.
- **Full `last_insert_id` Capture**: Extracts MySQL `OK_Packet` length-encoded `last_insert_id` automatically for `repo.create(doc)`.
- **Full MirORM Integration**: Plugs directly into `Orm.open(drv)` with `TableSchema`, `Repo`, `Query`, and RAII `Transaction`.

## Quick Start

```mirs
import { Orm } from "github.com/FireGuo1145/mirorm/mirorm";
import { MySql } from "github.com/FireGuo1145/mirorm-mysql/mysql";

fn main() -> i64 {
    let (drv, err) = MySql.connect("127.0.0.1", 3306, "root", "secret", "mydb");
    if err.is_err() { return 1; }
    var orm = Orm.open(drv);
    let (rows, _) = orm.table("users").all();
    return 0;
}
```
