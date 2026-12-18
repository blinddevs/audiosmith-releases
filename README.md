# AudioSmith builds

This repository holds installable builds of AudioSmith, the accessible audio
editor for Windows. The source code stays private; the app is free.

Each release carries one asset, `AudioSmith-<first>-<last>-app.zip`, which
unzips over an existing AudioSmith folder. The release notes say which build
it is, what changed, and the SHA-256 of the zip so a download can be checked.

AudioSmith itself reads the newest release from here when it checks for
updates:

    https://api.github.com/repos/blinddevs/audiosmith-releases/releases/latest

So the newest release must be the newest build: publish it as a normal
release, not a draft and not a pre-release, and give the tag the build
number, for example `v135`.
