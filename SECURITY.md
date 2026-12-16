# Security policy

CAE adds tools, instructions and hooks to Claude Code and Codex, so I take security reports seriously.

## Report a vulnerability

Please report it privately through GitHub: [Report a vulnerability](https://github.com/joesokhen/CAE/security/advisories/new). Don't open a public issue.

Include what you found, the steps to reproduce it, the CAE version and your macOS version. Leave out real notes, tokens or other private data.

I'll acknowledge your report within 7 days and keep you updated until it's resolved. Once a fix is released, I'll credit you in the advisory if you'd like.

## Supported versions

Only the latest release receives security fixes.

## Verifying a download

Download CAE only from this repository's [Releases](https://github.com/joesokhen/CAE/releases) page. Every release is signed and notarized for macOS and lists the SHA-256 checksum of each file. To check a download, run `shasum -a 256` on it in Terminal and compare the result with the release notes.
