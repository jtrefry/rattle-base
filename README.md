<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-base: Locks, clocks, and random bytes. None of them can panic. The picture is of Canyonfire, an orange rattlesnake in a red canyon.">
</p>

<h1 align="center">rattle-framework-base</h1>

<p align="center">
  <b>Locks, threads, clocks and random bytes for <a href="https://github.com/anthropics/rattle">Rattle</a>, in versions that cannot panic.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-base/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-base/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

This library has the basic tools that every other library here needs: locks, threads, clocks, logging, random bytes, and encoding bytes as text. They work like the ones in Rattle's standard library, with one difference: none of them can panic.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. This library is one of the parts they are built from, and you can also use it on its own.

## Why it is built this way

Our libraries and apps are proven never to panic. The compiler can only prove that if everything they call is proven too.

Rattle's standard `Mutex`, `thread::spawn` and `Instant` are allowed to panic in rare cases, for example when the system refuses to start a thread. So a proven app cannot use them. Without this library, every other library would need its own safe version of each one.

## An example

In this program, a second thread creates random names and adds them to a shared list. The main thread waits until there are three, and then prints them.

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

## What is included

| Name | What it does |
|---|---|
| `Mutex` | Protects a value that several threads share |
| `Watched` | A shared value that threads can wait on. One thread calls `change`, and another calls `wait_for` until the value is what it needs |
| `spawn` | Starts a thread. The compiler checks that the thread's code cannot panic either |
| `Moment` | Measures how long something takes, with `Moment::now()`, `elapsed`, `since` and `after` |
| `unix_time`, `pause` | The current time in UTC, and a way to wait |
| `random_bytes::<N>()` | Secure random bytes, for keys and unguessable names |
| `log`, `print` | Write a line to standard error, or text to standard output |
| `hex`, `base64`, `base64url` | Turn bytes into text and back, with `encode` and `decode`. Use `base64url` for text in links |

## Details

- `decode` returns `None` if the text is not valid. In `base64` and `base64url` it also refuses unusual spellings of the same value, such as missing or extra `=` signs.
- `hex` writes lowercase letters and reads both cases.
- If the system has no working clock, `Moment` measures zero and `unix_time` returns 1970. On Linux this does not happen in practice.

## How do I add this library to my app?

You can add this library with the framework script, or you can add it by hand. The Bazel module name is `rattle_framework_base`.

### How do I add it with the script?

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), the script adds this library and any other libraries that it needs. Run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add base
```

### How do I add it by hand?

If you set up your app by hand, clone this library next to the app and point Bazel at that folder. Add this to `MODULE.bazel`, and add `@rattle_framework_base//:base` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_base")
local_path_override(
    module_name = "rattle_framework_base",
    path = "../rattle-framework-base",
)
```

A hand-built app can also use the community registry. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for cloning a library and for using that registry.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its servers use this code for every lock, every thread, and every random number. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves what `hex`, `base64` and `base64url` return. Encoding writes exactly the letters that the standard asks for. Decoding returns exactly the bytes that the text stands for, and `None` for any other text. The sums with a `Moment` are proved too: `after` gives the moment that is exactly that much later, and `since` the exact time between two moments. What `Watched::change` and `wait_for` return is what your closure returned. You can read these rules in [specs/Lib.antt](specs/Lib.antt). A proof cannot say what a clock, a thread, the log or the random bytes of Linux do, so we use tests for those. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Canyonfire. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
