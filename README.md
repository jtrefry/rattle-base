<h1 align="center">rattle-base</h1>

<p align="center">
  <b>Locks, threads, time, and random bytes for <a href="https://github.com/anthropics/rattle">Rattle</a> that cannot panic.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Rattle's own `Mutex`, `thread::spawn` and `Instant` may panic, so a program that is proved never to panic cannot use them. This library has one of each that it can use, for every other library to share.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use std::io;
use std::time::Duration;

use base::{base64url, log, random_bytes, spawn, Watched};

/// Work that other threads have finished.
static DONE: Watched<u32> = Watched::new(0);

/// A name that nobody can guess.
pub fn token() -> io::Result<String> {
    Ok(base64url::encode(&random_bytes::<32>()?))
}

pub fn work() {
    spawn(|| {
        base::pause(Duration::from_millis(20));
        DONE.change(|done| *done = done.saturating_add(1));
    });
    // Waits without spinning, and wakes when the count changes.
    DONE.wait_for(|done| (*done > 0).then_some(()));
    log("the work is done");
}
```

`base64url::decode` gives `None` for text that is not base64url, and `random_bytes` gives an error if the system has none.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `Mutex`, `Watched` | A lock, and a value that threads can wait for |
| `spawn` | A thread |
| `Moment`, `unix_time`, `pause` | Time that passes, the time of day, and a wait |
| `random_bytes` | Bytes that nobody can guess, for keys and names |
| `log`, `print` | A line of output that cannot stop the program |
| `base64url` | Bytes as text that is safe in a link, and back |

## Until it is here

Most of this is in [rattle-http](https://github.com/jtrefry/rattle-http) today, and `random_bytes` is in [rattle-axum](https://github.com/jtrefry/rattle-axum). Apps reach all of it through `axum`: `axum::Mutex`, `axum::Moment`, `axum::random_bytes`.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its servers use the code that moves here for every lock, every thread, and every random number. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on Rattle's standard library only. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
