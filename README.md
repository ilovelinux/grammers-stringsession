# grammers-stringsession

![Crates.io Version](https://img.shields.io/crates/v/grammers-stringsession)
![Crates.io MSRV](https://img.shields.io/crates/msrv/grammers-stringsession?style=flat)
![Crates.io License](https://img.shields.io/crates/l/grammers-stringsession)
![Crates.io Size](https://img.shields.io/crates/size/grammers-stringsession)
[![status-badge](https://ci.codeberg.org/api/badges/18015/status.svg?events=push%2Crelease%2Ctag%2Cpull_request&workflow=test)](https://ci.codeberg.org/repos/18015)
[![status-badge](https://ci.codeberg.org/api/badges/18015/status.svg?events=push%2Ccron%2Cmanual&workflow=compatibility-matrix)](https://ci.codeberg.org/repos/18015)

Export and restore a [gramme.rs session] as a portable, versioned base64 string.

Inspired by [Telethon's `StringSession`].

## Install

```sh
cargo add grammers-stringsession
```

## Compatibility matrix

|`feature`|gramme.rs version|
|:---|:---|
|`grammers-session-0.9.0`|`~0.9.0`|
|`grammers-session` (default)|`>=0.10.0, <=0.11.0`|

## Example

```rust
# #[cfg(feature = "grammers-session-0.9.0")]
# extern crate grammers_session_0_9_0 as grammers_session;
# #[cfg(feature = "grammers-session-git")]
# extern crate grammers_session_git as grammers_session;
use grammers_session::storages::MemorySession;
use grammers_stringsession::{export, restore};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let session = MemorySession::default();
    // ...authenticate or restore the session as usual...

    let string_session = export(&session)?;

    let restored = MemorySession::default();
    restore(&restored, string_session).await?;

    Ok(())
}
```

See the [`export`] and [`restore`] documentation for more details.

## Format

Each session string is base64-encoded with a 3-byte header (two reserved bytes
plus a one-byte format version), so existing strings stay decodable as the
format evolves.

## License

Licensed under either MIT or Apache-2.0 at your option.

[gramme.rs session]: https://docs.rs/grammers-session
[Telethon's `StringSession`]: https://codeberg.org/Lonami/Telethon/src/branch/v1/telethon/sessions/string.py