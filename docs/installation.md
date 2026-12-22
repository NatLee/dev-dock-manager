[Back to the README](../README.md)

# Installation and settings

## Quick start

You need Linux with Docker running (the backend talks to `/var/run/docker.sock`). On Windows, use Docker inside WSL.

1. **Get the code with the image submodule:**

   ```bash
   git clone --recurse-submodules https://github.com/NatLee/dev-dock-manager.git
   cd dev-dock-manager
   # already cloned? git submodule update --init --recursive
   ```

2. **Build the desktop image** (it ends up as `gui-vnc`; a first build takes 10 to 30 minutes and about 7.8 GB):

   ```bash
   cd gui && docker compose build && cd ..
   ```

   Or pull a pre-built one from [natlee/gui-vnc](https://hub.docker.com/r/natlee/gui-vnc) and name it
   `gui-vnc`, because that's the name the backend starts containers from:

   ```bash
   docker pull natlee/gui-vnc:20260208-arm64
   docker tag natlee/gui-vnc:20260208-arm64 gui-vnc
   ```

3. **Set the secret key, create the network and start the stack:**

   ```bash
   cp .env.example .env
   sed -i "s|^DJANGO_SECRET_KEY=.*|DJANGO_SECRET_KEY=$(openssl rand -base64 48)|" .env
   docker network create d-gui-network
   docker compose build && docker compose up -d
   ```

   `DJANGO_SECRET_KEY` signs sessions and login tokens, so it has no default: compose stops with a clear
   message if it's missing. Debug pages stay off unless you set `DJANGO_DEBUG=1` in `.env`. The backend
   applies the database migrations when it starts. The `nvidia-cuda` service only prints
   "CUDA image ready" and exits.

4. **Create a superuser** to log in with:

   ```bash
   ./dev-tool.sh create-superuser
   ```

   It asks for a username and password (defaults `admin` / `1234`; change it on the Account page right
   after). To skip the prompts: `./scripts/dev-create-superuser.sh admin mypassword`. Everyone else gets an
   account from the **Users** page in the dashboard.

5. **Open http://localhost:8000/** and log in. It sends you to `/dashboard/containers`.

## Good to know

- **Opening it from another machine** just works: the dashboard talks to the API at whatever address it was
  opened from. `NEXT_PUBLIC_API_ORIGIN` in `frontend/.env.local` is only for running the frontend on its own
  (`npm run dev`), and Next.js bakes it in at build time.
- **Ports.** 8000 is the app, 8080 is the Traefik dashboard. Each desktop also takes the SSH port you pick.
- **Data and code.** `./src` is mounted into the backend, so the SQLite database (`src/db.sqlite3`) and the
  logs (`src/logs/`) end up there. Daphne doesn't reload when the code changes; `./dev-tool.sh backend-debug`
  does. The desktops are ordinary containers named after what you typed, so `docker ps` shows them.
- **Image name.** The backend creates containers from `DOCKER_IMAGE_NAME` (`gui-vnc` in
  `docker-compose.yml`) and only lists containers whose image has exactly that name, which is why a pulled
  image needs the `gui-vnc` tag.
- **Admin pages** (staff accounts): Django admin at `/api/__hidden_admin/`, Swagger at `/api/__hidden_swagger`,
  the RQ queue at `/api/__django-rq/`. The backend also has a Google sign-in endpoint
  (`/api/auth/google/token`) that the dashboard doesn't use.

### Users and permissions

- **Users** see and control only the desktops they created: the list, the terminal, NoVNC links, start,
  stop and remove, and the live notifications. Someone else's desktop answers 404, as if it didn't exist.
  Users change their own password on the **Account** page.
- **Admins** see everyone's desktops (with an Owner column), are the only ones who can create privileged
  containers, and manage accounts on the **Users** page: create users, make them admin or user, disable or
  enable them, set a new password. Admins can't demote or disable themselves, so there's always a way back in.
- It's Django's own user model: "admin" means `is_staff` + `is_superuser` (so the Django admin agrees),
  "disabled" means `is_active = False`, and new passwords go through `AUTH_PASSWORD_VALIDATORS`. A disabled
  account can't log in, and the tokens it already had stop working on the next request.
- Ownership is a Docker label (`dev-dock.owner`) on each desktop. Desktops created before this existed have
  no owner, so only admins see them.
- Account API (under `/dashboard/api/`): `GET me`, `POST me/password`; admins only: `GET`/`POST users`,
  `PATCH users/<id>`, `POST users/<id>/password`. Same routes and JSON as the Rust manager.

### Before you put it on a network

The backend holds the Docker socket, so an admin account is effectively root on the host. The Traefik
dashboard on 8080 runs with `--api.insecure`, so don't expose that port. NoVNC pages are protected by each
desktop's VNC password, not by the dashboard login.

## Nvidia Docker Support

Optional. With NVIDIA drivers and the NVIDIA Container Toolkit on the host, the create dialog lets you give a
container all GPUs (`/dashboard/api/nvdocker/check` tells the dashboard whether that works). The check runs
`nvidia-smi` in `nvidia/cuda:11.0.3-base-ubuntu20.04`; to use another CUDA image, set `NVIDIA_CHECK_IMAGE` in `.env`.

## Dev helper script

```bash
./dev-tool.sh --help
```

- `bash`: shell in the backend container (`d-gui-manager-web`).
- `create-superuser`: create a Django superuser.
- `backend-debug`: stop the supervised Daphne server and run `runserver` in the foreground, which reloads when
  the code changes.
- `supervisorctl`: manage the programs supervisord runs.
