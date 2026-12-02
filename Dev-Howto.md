# Developer How To

## Setup development environment

This listing describes all the steps that is needed in preparation to get
everything running on a development system.

1. Install dependencies and have them accessible in the `PATH`:
    - dotnet 8
    - java runtime environment
    - elm
    - `elm-live`
    - bash (on Windows you can use git bash or MSYS)
    - jq
    - docker
    - git
2. Clone the project including all submodules using git
3. Decide which pronto you want to use (see [Local pronto](#local-pronto)):
    - a **local pronto** (default for `build-and-run.sh`, no token needed), or
    - the shared pronto at `https://pronto.2complex.de`. You need a token for
      the development server from the maintainer.
4. Only if you want to run the docker stack: add a `.env` file in the project
   root with the following settings:
    ```conf
    GAME_SERVER_NAME="DEV <your server name>"
    GAME_SERVER_DOMAIN=http://localhost:8100
    PRONTO_URL=<your pronto url>
    PRONTO_TOKEN=<your token>
    PRONTO_DEVELOPER=true
    PRONTO_MAX_CLIENTS_ENABLED=true
    PRONTO_MAX_CLIENTS=10
    PRONTO_MAX_ROOMS_ENABLED=true
    PRONTO_MAX_ROOMS=10
    ```
    If you start this on a different maschine in your network, you have to
    provide the respective ip. In most cases `localhost` is enough and you wont
    leak any ip address.

    `PRONTO_MAX_*` is optional and can be set to any value or omitted entirely.

    This file is only read by `docker compose`. `build-and-run.sh` ignores it
    (see below).
5. Add a `maintenance.key` file in the project root with a random key of at
   least 32 characters, for example:
    ```bash
    openssl rand -hex 32 > maintenance.key
    ```
   Leading and trailing whitespace is ignored. This file is used for the docker
   setup and the `docker/update.sh` script. The server disables the
   `/api/maintenance` endpoint if the file is missing or the key is shorter than
   32 characters. After a wrong key all maintenance requests are rejected for 5
   seconds.

## Start local server

You can start a local server instance easily doing this:

1. Enter the `server/Werewolf` directory
2. Run the script `../build-and-run.sh`. This will build all dependencies and
   start the server afterwards. You can stop the server by pressing `q` or
   `Ctrl+C`.

It can happen in the initial setup that you have to run the build command
multiple times. Some code files are generated on the fly and the file index in
the build system isn't updated.

The server will start on port 8015 by default.

The script does **not** read the `.env` file in the project root. Without
further configuration the server registers itself as a developer server at a
local pronto:

| Variable | Default |
|-|-|
| `PRONTO_URL` | `http://localhost:5000` |
| `PRONTO_TOKEN` | `local-dev-token` |
| `PRONTO_DEVELOPER` | `true` |
| `GAME_SERVER_NAME` | `LOCAL dev` |
| `GAME_SERVER_WEBSERVER_PORT` | `8015` |
| `GAME_SERVER_DOMAIN` | `http://localhost:<port>` |

To change them, export the variables in your shell or put them in the file
`server/Werewolf/.env.local` (ignored by git). For example, to use the shared
pronto:

```conf
PRONTO_URL=https://pronto.2complex.de
PRONTO_TOKEN=<your token>
GAME_SERVER_NAME="DEV <your server name>"
```

## Run the tests

Run `./test.sh` in the project root. It runs all tests and writes an HTML
report to `TestResults/test-report.html` (ignored by git).

## Start UI live server

You can start the UI live server doing this:

1. Run the script `./elm-live.sh`

This script has auto update included and it will refresh the page when the elm
code has been changed. The server will start at port 8000 by default.

## Start docker stack

Execute in the project root the following command:

```bash
docker compose up
```

Optionally you will need `sudo` (on some linux installations), `--build` (if
you want to rebuild the stack) or `-d` (if you want to run this in background).

This will start the server at port 8100 and the ui on port 8004. You can update
the `docker-compose.yml` file to use different ones.

If you want to try out the maintenance mode, just run `docker/update.sh`. This
will build the new container in background, trigger the maintenance mode in the
running server instance and restart the server.

### Reverse proxy: block the maintenance endpoint

If the game server is reachable from the internet through a reverse proxy, block
`/api/maintenance` there. `docker/update.sh` sends its request directly to the
container on `localhost:8100`, so the proxy doesn't need to pass this path.
For nginx, add this to the `server { }` block that proxies the game server:

```nginx
location = /api/maintenance {
    return 404;
}
```

The server also protects the endpoint itself (a key of at least 32 characters,
a short lockout after a wrong key), but nobody outside needs to reach it.

## Access development server through the UI

Normally is the development server hidden and pronto wont provide them as game
server for the user. You can bypass this by just adding `?dev=1` or `&dev=1`
(depending on your current URL) to your URL and load the page. This changes the
UI into development mode, which is highlighted with a prefixed `(Dev)` in the
website title.

## Local pronto

Pronto is used as a matchmaker and server balancer. It tells the client which
server to use. A local pronto keeps your development setup independent of the
shared instance, and `build-and-run.sh` uses one by default.

The easiest way to do this, is to clone the pronto project,

```bash
git clone https://github.com/Garados007/pronto
```

create a text file `tokens.txt` in the pronto project root that contains the
line `local-dev-token` and start the docker stack.

```bash
docker compose up
```

This would start pronto at port 5000. The text file `tokens.txt` contains all
valid tokens with each line representing the whole token. Lines starting with
`#` are ignored. Create the file before the first start, otherwise docker
creates a directory with this name.

The UI asks the pronto from `prontoHost` in `ui/common/Config.elm`
(`https://pronto.2complex.de` by default). To find a server that is registered
at your local pronto, change it locally to `http://localhost:5000` and don't
commit this change. The UI image of the docker stack is built from the same
file, so this applies there too.
