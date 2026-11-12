# Application

[Krusader](https://krusader.org/)

## Description

Krusader is an advanced orthodox file manager for KDE and other desktops in the
Unix world. It is similar to the console-based GNU Midnight Commander, GNOME
Commander for the GNOME desktop environment, or Total Commander for Windows, all
of which can trace their paradigmatic features to the original Norton Commander
for DOS. It supports extensive archive handling, mounted filesystem support,
FTP, advanced search, viewer/editor, directory synchronisation, file content
comparisons, batch renaming, etc.

## Build notes

Latest stable Krusader release from Arch Linux.

## Usage

```bash
docker run -d \
    -p 5900:5900 \
    -p 6080:6080 \
    --name=<container name> \
    --privileged=true \
    -v <path for config files>:/config \
    -v /etc/localtime:/etc/localtime:ro \
    -e TEMP_FOLDER=<folder to store krusader temp files> \
    -e HTTPS_CERT_PATH=<path to cert file> \
    -e HTTPS_KEY_PATH=<path to key file> \
    -e WEBPAGE_TITLE=<name shown in browser tab> \
    -e VNC_PASSWORD=<password for web ui> \
    -e ENABLE_STARTUP_SCRIPTS=<yes|no> \
    -e STARTUP_SCRIPTS_MODE=<wait|parallel> \
    -e HEALTHCHECK_COMMAND=<command> \
    -e HEALTHCHECK_ACTION=<action> \
    -e HEALTHCHECK_HOSTNAME=<hostname> \
    -e UMASK=<umask for created files> \
    -e WEBUI_PORT=<port> \
    -e PUID=<uid for user> \
    -e PGID=<gid for user> \
    binhex/arch-krusader
```

Please replace all user variables in the above command defined by <> with the
correct values.

## Example

```bash
docker run -d \
    -p 5900:5900 \
    -p 6080:6080 \
    --name=krusader \
    --privileged=true \
    -v /apps/docker/krusader:/config \
    -v /etc/localtime:/etc/localtime:ro \
    -e TEMP_FOLDER=/config/krusader/tmp \
    -e WEBPAGE_TITLE=Tower \
    -e VNC_PASSWORD=mypassword \
    -e ENABLE_STARTUP_SCRIPTS=yes \
    -e STARTUP_SCRIPTS_MODE=wait \
    -e UMASK=000 \
    -e WEBUI_PORT=6080 \
    -e PUID=0 \
    -e PGID=0 \
    binhex/arch-krusader
```

If you do specify a password for the web ui via the env var 'VNC_PASSWORD' then
it MUST be 6 characters or longer, otherwise it will be ignored.

## Access via web interface (noVNC)

`http://<host ip>:<host port>/vnc.html?resize=remote&host=<host ip>&port=<host
port>&&autoconnect=1`

e.g.:-

`http://192.168.1.10:6080/vnc.html?resize=remote&host=192.168.1.10&port=6080&&autoconnect=1`

## Access via VNC client

`<host ip>::<host port>`

e.g.:-

`192.168.1.10::5900`

## Notes

`ENABLE_STARTUP_SCRIPTS` when set to `yes` will allow a user to install
additional packages from the official Arch Repository or the Arch User
Repository (AUR) via scripts located in the folder `/config/home/scripts/`. A
sample script is located at `/config/home/scripts/example-startup-script.sh`
with comments to guide the user on script creation.

`STARTUP_SCRIPTS_MODE` controls how the startup scripts are executed, set to
`wait` (default) to run each script in turn and wait for it to complete before
the next script runs, or `parallel` to run all scripts at the same time.

User ID (PUID) and Group ID (PGID) can be found by issuing the following command
for the user you want to run the container as:-

```bash
id <username>
```

Running Krusader as user root is NOT recommended and may lead to problems,
please use PUID and PGID to run as another user.
___
If you appreciate my work, then please consider buying me a beer  :D

[![PayPal donation](https://www.paypal.com/en_US/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MM5E27UX6AUU4)

[Documentation](https://github.com/binhex/documentation) | [Support forum](https://forums.unraid.nets/topic/71764-support-binhex-krusader/)
