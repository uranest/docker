# docker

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

## Examples

This is a reusable library. It stays in [uranest](https://github.com/uranest).
Apps and demos that use it live on [mohammedhrima](https://github.com/mohammedhrima).
