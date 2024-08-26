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
3. Obtain pronto token for the development server
4. Add a `.env` file in the project root with the following settings:
    ```conf
    GAME_SERVER_NAME="DEV <your server name>"
    GAME_SERVER_DOMAIN=http://localhost:8015
    PRONTO_URL=https://pronto.2complex.de
    PRONTO_TOKEN=<your token>
    PRONTO_DEVELOPER=true
    PRONTO_MAX_CLIENTS_ENABLED=true
    PRONTO_MAX_CLIENTS=10
    PRONTO_MAX_ROOMS_ENABLED=true
    PRONTO_MAX_ROOMS=10
    ```
    You can use any port in the `GAME_SERVER_DOMAIN` section. If you start this
    on a different maschine in your network, you have to provide the respective
    ip. In most cases `localhost` is enough and you wont leak any ip address.

    `PRONTO_MAX_*` is optional and can be set to any value or omitted entirely.
5. Add a `maintenance.key` file in the project root with a random string. No
   trailing whitespace or newline is allowed. This file is used for the docker
   setup and the `docker/update.sh` script.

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

## Access development server through the UI

Normally is the development server hidden and pronto wont provide them as game
server for the user. You can bypass this by just adding `?dev=1` or `&dev=1`
(depending on your current URL) to your URL and load the page. This changes the
UI into development mode, which is highlighted with a prefixed `(Dev)` in the
website title.

## Local pronto

Pronto is used as a matchmaker and server balancer. It tells the client which
server to use. Normally there is no reason to not use the existing instance but
if you want you can spin up your own pronto instance.

The easiest way to do this, is to clone the pronto project,

```bash
git clone https://github.com/Garados007/pronto
```

create an empty text file `tokens.txt` in the project root and start the docker
stack.

```bash
docker compose up
```

This would start pronto at port 5000. The text file `tokens.txt` contains all
valid tokens with each line representing the whole token. Lines starting with
`#` are ignored.

After that you have to update the configuration (see above) and if you run the
UI without docker you have also to update the `ui/common/Config.elm` file.
