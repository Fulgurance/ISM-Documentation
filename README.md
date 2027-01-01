# ISM documentation

To build from source, run `crystal build Main.cr --release --link-flags="-fuse-ld=bfd -Wl,-z,relro,-z,now,-z,noexecstack -pie" -o ism` at the ISM checkout root. See [worker preparation](Architecture.md#workers-and-checkpoints) before installing the executable and matching sources.

For recovery after an interrupted build, see [private workspaces](Architecture.md#private-workspaces) and [checkpoint controls](Commands.md#software-installwithoutcheckpoint-iwc).

Begin with `ism version show`, `ism settings show` and `ism plan show`. These commands help you identify your installation, the selected destination and any pending work.

| Guide | Read online | Offline HTML |
| --- | --- | --- |
| Browse all 198 commands and menus with examples | [Command reference](Commands.md) | [Download](https://github.com/Fulgurance/ISM-Documentation/raw/refs/heads/master/ISM-Commands.html) |
| Write a port with the Installer.cr API | [Installer API](Installer-API.md) | [Download](https://github.com/Fulgurance/ISM-Documentation/raw/refs/heads/master/ISM-Installer-API.html) |
| Follow the installation process and explore design decisions | [How ISM works](Architecture.md) | [Download](https://github.com/Fulgurance/ISM-Documentation/raw/refs/heads/master/ISM-Architecture.html) |

Open any of the three HTML files directly in a browser. Keep them together to switch manuals offline. Press / to search, use the arrow keys to browse and export any notes before closing. External source links need an internet connection.

The examples are independent. Some require particular ports, an installed release or a configured target. Check the selected disk before resolving any storage changes.

## Source history

[Commit reports](Commits/) record changes to [ISM](https://github.com/Fulgurance/ISM). Reports use `Commits/YYYY-MM-DD_HH-MM-SS_UTC/<full-commit-hash>.pdf`. The folder uses the Git committer time in UTC. Reports created in the same second share a directory. Nine historical reports from 4–5 June 2024 retain their recorded timestamps because their commits were absent from local history. The manuals link to the master branch, which can change after publication.

See [live compilation measurement](Architecture.md#live-compilation-measurement) for host setup, fallback behaviour and signed evidence. Follow [the monitor installation steps](https://github.com/Fulgurance/ISM#measure-a-build) before enabling it. The policy generator writes a candidate for manual review. See [fallback selection](Architecture.md#choosing-a-fallback) and [target protections](Commands.md#target-protections) before changing defaults.
