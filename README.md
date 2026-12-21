<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">docker</h1>

<p align="center">
  Container model for <a href="https://github.com/uranest/ura">ura</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
</p>

---

Container model for Ura. Fill a `Container`, then start it.

```ura
use "@/docker"

pg Container = Container::new("postgres:16")
pg.name = "ura-pg"
pg.port(5432, 5432)
pg.env("POSTGRES_PASSWORD", "ura")
match pg.start():
    case ok(): pg.ready()
pg.stop()
```

Talks to the Docker Engine API on `DOCKER_HOST`, then `/run/user/<uid>/docker.sock`, then `/var/run/docker.sock`.

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

No demo app in this tree uses it yet.
