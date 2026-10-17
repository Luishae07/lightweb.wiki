# lwserve: run your own site

`lwserve` serves a folder of pages as a Light.web site and registers its name with the name service.

## Install

Linux and macOS:

```
curl -fsSL https://raw.githubusercontent.com/Luishae07/lightweb/main/install.sh | sh
```

Windows: download `lwserve-windows-amd64.exe` from the [latest release](https://github.com/Luishae07/lightweb/releases/latest).

## Run a site

Make a folder with a front page, `index.sf`, then:

```
lwserve -name mysite.nerd -bore -dir ./pages
```

- `-bore` opens a free public tunnel through bore.pub by itself, registers the address it is given, and does it again if the tunnel restarts. If bore is not installed, the prebuilt program is downloaded to `~/.lightweb/bin`.
- Your pages stay encrypted all the way; the relay only passes the traffic on.
- Keep the `.lw` folder that appears inside your pages folder: it holds the keys that prove the name is yours.

## Options

| Option | Meaning |
|---|---|
| `-name` | the name of your site, for example `mysite.nerd` (required) |
| `-dir` | the folder with your pages (default: the current folder) |
| `-bore` | open a tunnel and advertise it automatically |
| `-bore-server` | the bore relay to use (default `bore.pub`) |
| `-advertise host:port` | a public address you already have, instead of `-bore` |
| `-listen` | the local address to listen on (default `:7100`) |
| `-sfw` | the address of the name service (found automatically when left out) |
| `-data` | where the site's keys are kept (default: `<dir>/.lw`) |
| `-version` | print the version |

Use either `-bore` or `-advertise`, not both.

## Names

A name looks like `site.ending`. The ending (`.nerd`, `.cool`, `.wiki` ...) must exist, and the site part may use letters, digits and `-`. Names are first come, first served, and only the owner's keys can change where a name points.

## Pictures and sound

Put image and audio files in the same folder. Refer to them by file name: `image "photo.png"`.
