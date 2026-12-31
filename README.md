# Redis from scratch, in Rust

[![CodeCrafters progress](https://backend.codecrafters.io/progress/redis/015ede0f-5944-44e8-a23f-6eab4047be7f)](https://app.codecrafters.io/users/akashdp3)

A small Redis-compatible server, written to learn how Redis works on the inside. It speaks the Redis wire protocol (RESP) over TCP, so the standard `redis-cli` can talk to it.

I built it by working through the [CodeCrafters "Build Your Own Redis"](https://codecrafters.io/challenges/redis) challenge. It is a learning project, not a replacement for Redis.

## Try it

You need [Rust](https://rustup.rs) and `redis-cli`.

```sh
# Start a primary
cargo run -- --port 6379

# In a second terminal, start a replica
cargo run -- --port 6380 --replicaof "127.0.0.1 6379"
```

Then, in a third terminal:

```console
$ redis-cli -p 6379 set lang rust
OK
$ redis-cli -p 6379 wait 1 500    # how many replicas have it?
(integer) 1
$ redis-cli -p 6380 get lang      # read it from the replica
"rust"
```

### Options

| Flag | Default | What it does |
| --- | --- | --- |
| `--port` | `6379` | Port to listen on (always on `127.0.0.1`) |
| `--replicaof "<host> <port>"` | none | Start as a replica of another server |
| `--dir`, `--dbfilename` | none | Load an existing RDB file at startup |

## What works

| Area | Commands |
| --- | --- |
| Basics | `PING` `ECHO` `SET` (with `EX` / `PX`) `GET` `INCR` `KEYS` `TYPE` |
| Lists | `LPUSH` `RPUSH` `LPOP` `BLPOP` `LRANGE` `LLEN` |
| Streams | `XADD` `XRANGE` `XREAD` (with `BLOCK`) |
| Sorted sets | `ZADD` `ZRANK` `ZRANGE` `ZCARD` `ZSCORE` `ZREM` |
| Geo | `GEOADD` `GEOPOS` `GEODIST` `GEOSEARCH` |
| Transactions | `MULTI` `EXEC` `DISCARD` |
| Pub/sub | `SUBSCRIBE` `UNSUBSCRIBE` `PUBLISH` |
| Replication | `REPLCONF` `PSYNC` `WAIT` `INFO replication` |
| Access control | `AUTH` `ACL WHOAMI` `ACL GETUSER` `ACL SETUSER` |
| Config | `CONFIG GET dir` `CONFIG GET dbfilename` |

## How it works

```text
redis-cli ──TCP──▶ server/conn.rs ──▶ handler ──▶ command/*.rs ──▶ store
                   finds one full      auth,        parse and       keys, users,
                   RESP frame          MULTI queue, run one         subscribers,
                                       pub/sub mode command         replicas
```

- **One Tokio task per client.** All tasks share a single store behind an async mutex, so commands run one at a time.
- **Framing.** Bytes collect in a buffer until a whole RESP command has arrived, so a command split across TCP packets still parses.
- **Blocking commands.** `BLPOP` and `XREAD BLOCK` wait on a Tokio `Notify` without holding the lock, so other clients keep working.
- **Replication.** A replica connects, completes the `PING` / `REPLCONF` / `PSYNC` handshake, then applies the writes the primary sends. `WAIT` asks each replica for its offset and counts those that have caught up.
- **Geo.** Coordinates are packed into a sorted-set score by interleaving the bits of latitude and longitude, as Redis does.

| Path | What's there |
| --- | --- |
| `src/server/` | TCP listener, connection buffer, replica handshake |
| `src/handler/` | Per-client loop, transactions, sending writes to replicas |
| `src/command/` | One file for most commands: parsing and execution |
| `src/store/` | In-memory data, config, ACL users |
| `src/resp.rs` | RESP encoding and decoding |
| `src/rdb_parser.rs` | RDB file reader |

## Known gaps

- Only `SET` is sent to replicas, and without its expiry. Other writes stay on the primary.
- A new replica starts empty. It gets writes made after it connects, not the data already on the primary.
- A `SET` queued inside `MULTI` reaches replicas straight away, even if you then `DISCARD`.
- `WATCH` is accepted but doesn't abort a transaction yet when the key changes.
- `GEOSEARCH` supports only `FROMLONLAT` with `BYRADIUS`, and always reads the radius as metres.
- `SET` options must be uppercase (`EX`, not `ex`).
- RDB files are read at startup but never written, so data is lost when the server stops.
