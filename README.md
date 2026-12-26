<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-base: Locks, clocks, and random bytes. None of them can panic. The picture is of Canyonfire, an orange rattlesnake in a red canyon.">
</p>

<h1 align="center">rattle-base</h1>

<p align="center">
  <b>Locks, threads, time, and random bytes for <a href="https://github.com/anthropics/rattle">Rattle</a> that cannot panic.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-base/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-base/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Rattle's own `Mutex`, `thread::spawn` and `Instant` may panic, so a program that is proved never to panic cannot use them. This library has one of each that it can use, for every other library to share.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is under both. Use it directly for something of your own.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::io;
use std::sync::Arc;
use std::time::Duration;

use base::{base64url, log, pause, print, random_bytes, spawn, Watched};

/// A name that nobody can guess.
fn token() -> io::Result<String> {
    Ok(base64url::encode(&random_bytes::<32>()?))
}

fn main() {
    let made = Arc::new(Watched::new(Vec::new()));
    let tokens = Arc::clone(&made);
    spawn(move || loop {
        match token() {
            Ok(token) => tokens.change(|tokens| tokens.push(token)),
            Err(_) => log("the system gave no random bytes"),
        }
        pause(Duration::from_millis(20));
    });
    // Sleeps until there are three, and wakes when the list changes.
    let three = made.wait_for(|made| (made.len() >= 3).then(|| made.join("\n")));
    print(&format!("{three}\n"));
}
```

It prints three names such as `IP5HABiOaZkciF85J6yacwoWpDY2YaFFbYH40DdD-o`. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `Mutex` | A lock around a value |
| `Watched` | A locked value that threads can wait for. `change` it, or `wait_for` something in it |
| `spawn` | A thread. The compiler checks that its work cannot panic either |
| `Moment` | How long something takes: `Moment::now()`, `elapsed`, `since`, `after` |
| `unix_time`, `pause` | The time of day in UTC, and a wait |
| `random_bytes::<N>()` | Bytes that nobody can guess, for keys and names. An error if the system has none |
| `log`, `print` | A line to standard error, and text to standard output. Neither can stop the program |
| `hex`, `base64`, `base64url` | Bytes as text, with `encode` and `decode`. `base64url` is safe in a link |

`decode` gives `None` for text that is not valid. Each value has one spelling in `base64` and `base64url`: missing or extra `=`, and bits left over at the end, are refused. `hex` is written in lowercase and read in either case.

If the system has no clock, which Linux does not do in practice, `Moment` measures zero and `unix_time` says 1970. Nothing stops.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add base
```

In any other, add this to `MODULE.bazel`, and `@rattle_base//:base` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_base")
local_path_override(
    module_name = "rattle_base",
    path = "../rattle-base",
)
```

Rattle has no package registry, so an app names the folder of each library it uses.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its servers use this code for every lock, every thread, and every random number. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **A thread can still wait forever,** if nothing ever changes what it waits for, or if it locks the same `Mutex` twice.
- **Running out of memory** still ends the process.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on Rattle's standard library only. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Canyonfire. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
