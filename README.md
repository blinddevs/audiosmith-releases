# AudioSmith builds

This repository holds installable builds of AudioSmith, the accessible audio
editor for Windows. The source code stays private; the app is free.

There is one release, tagged `latest`, and it always holds the newest build.
The build number is in the release title (`135`) and in the notes
(`AudioSmith build 135 ...`), which is what the app reads.

The release carries one asset, `AudioSmith-<first>-<last>-app.zip`, which
unzips over an existing AudioSmith folder. The notes also give the SHA-256 of
that zip, so a download can be checked: the app compares the file against the
first 64-character hex string in the notes and throws it away when they
differ.

AudioSmith reads this release when it checks for updates:

    https://api.github.com/repos/blinddevs/audiosmith-releases/releases/latest

That endpoint returns the newest release that is not a draft and not a
pre-release, whatever its tag is called, so the newest build must be the one
published here.

## Publishing a new build

GitHub allows one release per tag, so a new build replaces this one:

1. Delete the existing `latest` release (its tag stays behind; that is
   harmless).
2. Create a release with tag `latest`, the build number as the title, the
   player-facing notes as the body, and the zip's SHA-256 in the notes.
3. Attach the app zip.
4. Keep it a normal release: a draft or a pre-release is invisible to
   `releases/latest`.
