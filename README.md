# sekitekko.blood

Standalone Blood dev-console (jishaku analog) for any Discord bot.

## Jishaku Parity

| Command | Jishaku | Sekitekko | Status |
|---------|---------|-----------|--------|
| Shell | `jsk shell` | `skk sh` | Stub |
| Git | `jsk git` | `skk git` | Stub |
| Eval | `jsk py` | `skk py` | Stub |
| Query | `jsk query` | `skk query` | Stub |
| Info | `jsk info` | `skk info` | Stub |
| Reload | `jsk reload` | `skk reload` | Stub |

## Caps (minimal)

| Dep | Caps | Why |
|-----|------|-----|
| discord | [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio] | Bot ops |
| pty | (allow_ffi) | Shell subprocess |
| pg | [.Clock, .Fs, .Net, .Random] | DB TLS + queries |

## Adoption

Two lines of bot code — one enum variant, one match arm — and `/skk ...` works.
Registered by discord.blood's normal `register: .Global` flow since every skk
command derives `discord.SlashCommand`.

```blood
// In your bot's package.blood:
Dep {
  name: "sekitekko"
  source: .Git { url: "...", tag: "vX.Y.Z", path: "" }
  caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
}

// Your bot's main.blood:
@derive(discord.Events)
enum Bot {
    Play(music.Play),
    // ...your commands...
    Sekitekko(sekitekko.Events),          // the one line that adopts skk
    Other(discord.CommandData),
}

fn on_event(ctx: discord.Context, event: Bot) needs { discord.Io } fails { discord.Error } {
    match event {
        .Play(c) => c.run(ctx)?,
        .Sekitekko(e) => sekitekko.run(e, ctx)?,   // one arm, owner-gate inside
        .Other(_) => ctx.reply("Unknown command.")?,
    }
}
```

The export contract sekitekko guarantees (the whole consumer-facing API):

- `pub enum Events` — `@derive(discord.Events)` enum holding every skk command struct.
- `pub fn run(e: Events, ctx: discord.Context) needs { discord.Io, std.sys.Env } fails { discord.Error }` —
  dispatches to the handlers and enforces the owner gate (owner IDs from env, e.g. `SEKITEKKO_OWNERS`)
  itself; consumers write zero permission code.
- No per-call setup: no `sekitekko.New(...)`, no state threaded by the consumer.
  (The earlier `console.New(client, [ids])` sketch is superseded — owner IDs move to env.)

There is no cog reloading (Blood is compiled; see design doc). Command-name
collisions with the host bot are a compile error; skk command names keep their
`dev_*`/`bot_*`/`skk_*` prefixes to stay collision-safe.

## TODO (Pass 3)

- pty/lua/pg wiring (deps present, handlers stubbed)
- Full env scrubber (currently pattern subset)
- Gateway wiring for slash commands
