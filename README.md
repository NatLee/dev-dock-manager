![Dev Dock Manager (Django): a self-hosted dashboard that hands everyone on one machine their own Linux desktop, in the browser (NoVNC), in a web terminal or over SSH](docs/images/cover.webp)

<div align="center">

# **Dev Dock Manager**

<a href="./LICENSE"><img src="https://img.shields.io/github/license/NatLee/dev-dock-manager" alt="License: MIT"></a>

</div>

Dev Dock Manager is a small self-hosted dashboard for handing out Linux desktops on one machine. Each person logs in, creates a container from the [dev-dock](https://github.com/NatLee/dev-dock) image, and gets a full Xfce desktop in the browser, a web terminal and an SSH port, without touching Docker themselves.

The API is Django (with Django REST framework and Channels for WebSockets), the dashboard is Next.js, and Traefik sits in front of both.

> [!TIP]
> **Starting fresh? Use [dev-dock-manager-rust](https://github.com/NatLee/dev-dock-manager-rust).** It's the same dashboard, permissions and account pages with a much lighter backend ([the numbers](docs/comparison.md)). This Django version stays maintained as the older alternative, for example if you want the Django admin or Python.

## What it does

- **Desktops on demand.** Pick a name, passwords and an SSH port, and a fresh Xfce desktop appears in the list.
- **Three ways in.** The desktop in a browser tab (NoVNC), a web terminal, or plain SSH.
- **Everyone minds their own.** People see and control only the desktops they created; admins see all of them.
- **Accounts built in.** Admins create, disable and promote users from the Users page.
- **Live status.** Created, started and stopped arrive over a WebSocket, so nobody has to press refresh.
- **GPU if you have one.** Give a container all NVIDIA GPUs with a tick in the create dialog.
- **Django underneath.** Django admin, Swagger and the job queue pages are there for staff accounts.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/create.gif" alt="Filling in the create dialog for a new container" width="100%">
      <br><b>Create a desktop</b><br>Name, passwords, SSH port, and it is on its way
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/novnc.gif" alt="A desktop opened in the browser through NoVNC" width="100%">
      <br><b>Use it in the browser</b><br>The full Xfce desktop through NoVNC
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/console.gif" alt="The web terminal of a container" width="100%">
      <br><b>Open a terminal</b><br>A root shell without leaving the dashboard
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/login.gif" alt="Logging in to the dashboard" width="100%">
      <br><b>Log in</b><br>One dashboard, one account per person
    </td>
  </tr>
</table>

## Quick start

You need Linux with Docker running. On Windows, use Docker inside WSL.

```bash
git clone --recurse-submodules https://github.com/NatLee/dev-dock-manager.git
cd dev-dock-manager

# the desktop image: 10 to 30 minutes and about 7.8 GB the first time
(cd gui && docker compose build)

# the secret that signs sessions and login tokens, the network, the stack
cp .env.example .env
sed -i "s|^DJANGO_SECRET_KEY=.*|DJANGO_SECRET_KEY=$(openssl rand -base64 48)|" .env
docker network create d-gui-network
docker compose build && docker compose up -d

# the first admin
./dev-tool.sh create-superuser
```

Open <http://localhost:8000/> and log in. `create-superuser` suggests `admin` / `1234`; change it on the Account page right after.

The [installation guide](docs/installation.md) explains each step and how to use a pre-built desktop image instead.

> [!WARNING]
> The backend holds the Docker socket, so an admin account is effectively root on the host. The Traefik dashboard on port 8080 has no login: don't expose it. Read [before you put it on a network](docs/installation.md#before-you-put-it-on-a-network).

## Documentation

| Document | What's in it |
|---|---|
| [Installation and settings](docs/installation.md) | Every install step, ports and data, admin pages, users and permissions, NVIDIA GPUs, the helper script |
| [How it works](docs/how-it-works.md) | Architecture, and what each click does behind the scenes |
| [Comparison](docs/comparison.md) | The Dev Dock family, and this version measured against the Rust one |

It grew out of [dev-dock](https://github.com/NatLee/dev-dock) and [Django Docker GUI](https://github.com/NatLee/django-docker-gui) (a web UI for Docker with a terminal).

## License

[MIT](./LICENSE)
