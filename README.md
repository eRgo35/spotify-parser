<p align="center">
  <img src="docs/images/readme/hero.svg" width="100%" alt="spotify-parser, a Rust library: a Spotify album, track or playlist URL goes in, track names such as Rick Astley - Never Gonna Give You Up come out. No API key.">
</p>

<p align="center">
  <a href="https://crates.io/crates/spotify-parser"><img src="https://img.shields.io/crates/v/spotify-parser.svg" alt="spotify-parser on crates.io"></a>
  <a href="https://docs.rs/spotify-parser"><img src="https://img.shields.io/docsrs/spotify-parser" alt="Documentation on docs.rs"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-MIT--0-4B4FE0" alt="MIT-0 license"></a>
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="#blocking-or-async">Blocking or async</a> ·
  <a href="https://docs.rs/spotify-parser">API docs</a>
</p>

# Spotify Parser

This crate allows to quickly ~~scrape~~ retrieve Spotify track title and artist from provided url.

```rust
let tracks = spotify_parser::retrieve_async_url(
    "https://open.spotify.com/album/6eUW0wxWtzkFdaEFsTJto6",
).await?;
// ["Rick Astley - Never Gonna Give You Up", ...]
```

Track, album and playlist URLs are supported (including `open.spotify.com/intl-xx/...`
links). Anything else returns `ParseError::InvalidUrl` without a network request;
network and page errors are returned as `ParseError::Request` / `ParseError::Parse`
instead of panicking.

## Install

```sh
cargo add spotify-parser
```

## Blocking or async

Both functions take a URL and return the same `Result<Vec<String>, ParseError>`:

| Function | Use it |
| --- | --- |
| `retrieve_async_url(url).await` | in async code |
| `retrieve_url(url)` | in blocking code; don't call it from an async runtime |

## How it works

The names are read from Spotify's public embed pages, so no API key is needed. If
Spotify changes those pages, you get `ParseError::Parse` until the crate is updated.
This project is not affiliated with Spotify.
