# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: locks, threads, time, random bytes, log, and bytes as text, with no panics. Anything else belongs in another library.
- It may be built on Rattle's standard library only, and nothing else.
- Most libraries are built on this one, so a change here reaches them. `rattle-framework-json`, `rattle-framework-crypto`, `rattle-framework-gzip`, and `rattle-framework-html` depend only on Rattle. Add only what several libraries need, and nothing that an app could do without.
- `sync.rt` and `clock.rt` are in the Rattle dialect, because they call what the standard library offers only there. Keep everything else in the Rust dialect.
- `hex`, `base64` and `base64url` have contracts that say exactly what they return, and so do the sums with a `Moment`. Give a new way to write bytes as text one too. What clocks, threads and random bytes do is tested.
- A function that reads no clock and waits for no thread is `#[total]`, so the compiler proves that it returns.
- `README.md` shows `examples/token.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
