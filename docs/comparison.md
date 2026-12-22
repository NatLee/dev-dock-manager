[Back to the README](../README.md)

# The Dev Dock family, compared

## The Dev Dock family

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/family-dark.webp">
    <img src="images/family-light.webp" alt="The Dev Dock family: dev-dock builds the gui-vnc desktop image; dev-dock-manager (Django) and dev-dock-manager-rust (Rust) include it as the gui/ submodule and start one gui-vnc container per environment through the Docker socket">
  </picture>
</p>

| Repo | What it is |
|---|---|
| [dev-dock](https://github.com/NatLee/dev-dock) | The `gui-vnc` image: Xfce desktop, VNC, noVNC and SSH in one container. Included here as `gui/`. |
| [dev-dock-manager-rust](https://github.com/NatLee/dev-dock-manager-rust) | **The recommended manager.** The same dashboard with a Rust API. |
| **dev-dock-manager** (this repo) | The older version, with a Django (Python) API. |

The two managers look the same from the browser, enforce the same permissions and start the same
containers, so pick one per machine. Measured side by side on the same machine (medians; how it was measured
is in the [Rust repo](https://github.com/NatLee/dev-dock-manager-rust/blob/main/docs/comparison.md#why-this-one)):

| Measured (median) | dev-dock-manager (this repo) | dev-dock-manager-rust |
|---|---|---|
| Backend image size | 687 MB | 144 MB |
| Backend memory when idle | 175 MiB | 5.5 MiB |
| Start-up (`docker start` → API answers) | 18.6 s | 3.0 s |
| Log in | 223 ms | 44 ms |
| Container list | 593 ms | 485 ms |
| Image list | 224 ms | 143 ms |

The machine was busy with other work while measuring, so compare the columns with each other rather than
with an idle machine. Start-up includes applying migrations and collecting static files before Daphne
starts. The two lists used to take 8.4 s and 13.5 s on the same machine, because docker-py inspected every
container and image on the Docker host and the container list also asked Docker for its disk usage; now
they make one list call and inspect only the desktops you may see.

| | dev-dock-manager | dev-dock-manager-rust |
|---|---|---|
| API | Django + Daphne, run by supervisord | one Rust binary (axum, bollard) |
| Background jobs | a separate `rqworker` process (RQ) | a worker task inside the API process |
| Users | Django users in SQLite | `users` table in SQLite, Argon2 password hashes |
| Login tokens | access 60 hours, refresh 1 day | access 1 hour, refresh 1 day |
| Extras | Django admin, Swagger and RQ pages | `/health` |
