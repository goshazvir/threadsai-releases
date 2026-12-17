# ThreadPilot client releases

Install-ready versions of ThreadPilot are published here. Each one is built
automatically, checked for leaks and signed. Nothing is uploaded here by hand.

## Install

One command in Terminal (macOS):

```bash
bash <(curl -fsSL https://threadpilot-self.vercel.app/install.sh)
```

Before you run it, download the settings file `threadsai.env` from the
ThreadPilot dashboard: **Settings → Connection → "Download threadsai.env"**.
The installer looks for it in your Downloads folder; if the file is somewhere
else, pass the path:

```bash
bash <(curl -fsSL https://threadpilot-self.vercel.app/install.sh) /path/to/threadsai.env
```

The installer downloads the latest release from this repository, verifies the
signature and sets up the launch. You need neither Git nor access to our
source repository.

## Why this repository is public

So that the install works before a person has an account: the installer
downloads the archive before any sign-in. A private repository would mean
handing an access token to everyone, which is the same as public, with an
extra step and the risk of a leaked token.

The archive holds nothing that is not already on every user's computer: the
browser extension and the local launch service. Server code, the prompts sent
to the model and the keys stay on the server and never reach the archive.
Every build checks this automatically and fails if anything extra got in.

## Verifying a release

The installer verifies the signature itself and refuses to install a modified
archive. To check by hand:

```bash
minisign -Vm threadsai-client-<version>.zip \
         -x threadsai-client-<version>.zip.minisig \
         -P RWTbdwMhi7xU79V3VYUj5uFbS1GdTaEyl7BvEkt2OvfN6Jj/LaPrvp+B
```

`Signature and comment signature verified` means we built the archive and it
has not changed since. Any other answer means the file was altered: do not
install it.

The checksum is in the `.sha256` file next to the archive:

```bash
shasum -a 256 -c threadsai-client-<version>.zip.sha256
```

## What each release contains

| File | What it is |
|---|---|
| `threadsai-client-<version>.zip` | the product |
| `...zip.minisig` | the signature |
| `...zip.sha256` | the checksum |

The "Source code" files GitHub adds automatically are the contents of **this**
repository, that is, only this README. They do not contain the product's
source code.

## Support

Questions and access: [@GeorgeTalksMagic](https://t.me/GeorgeTalksMagic).
