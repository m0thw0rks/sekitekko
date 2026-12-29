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

```blood
// In your bot's package.blood:
Dep {
  name: "sekitekko"
  source: .Git { url: "...", tag: "vX.Y.Z", path: "" }
  caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
}

// In your bot:
let console = sekitekko.New(client, [123456789u64])
// Wire skk commands to console handlers
```

## TODO (Pass 3)

- pty/lua/pg wiring (deps present, handlers stubbed)
- Full env scrubber (currently pattern subset)
- Gateway wiring for slash commands
