# Install on Android

You can install UniqueBible App on Android via Termux

# Set up Termux

Read https://github.com/eliranwong/toolmate/blob/main/package/toolmate/docs/Termux%20Setup.md

# Install UniqueBible App

> pip install uniquebible

# Install UniqueBible App together with toolmate lite

> pip install toolmate_lite[bible]

Supporting modes on Termux:

CLI examples:

Single-turn local access, e.g. John 3:16:

> ub John 3:16

Multiple-turn local access:

> ub

Http server:

> ubhttp

Open http://localhost:8080 on mobile browser

Single-turn remote access, e.g. John 3:16:

> uba John 3:16

Multiple-turn remote access:

> uba
