# How ISM works

Follow a request from the host to the installed files. Select a chapter to begin.

[Glossary](#glossary)

Each chapter gives an example, explains the design and describes what to check. Follow the links to definitions and source code.

## Getting started

```sh
ism version show
```

**How to use it**

Check the version first. Run ism settings show to locate the destination, then inspect ism plan show before changing anything.

**Why ISM does this**

The host runs ISM. A target is the system you want to manage. In a live VM these can be completely different installations.

**What to check**

If you expected a new system under /mnt/ism and see / instead, stop. Select the intended destination before proposing any disk change.

[Source](https://github.com/Fulgurance/ISM/blob/master/Main.cr) · [Glossary](#glossary)

## Finding software

On a fresh trusted x86-64 host, install Libgit2 1.9 development files, Bubblewrap with --ro-bind-fd, setpriv, Crystal, a current CA bundle and the matching ISM sources. The repository reader uses the existing subordinate identity range. First verify the host libraries through a trusted installation. Generate an inventory from a temporary build with the same compiler and linker options as the reader. Review every path and digest before installing it. A digest taken from a compromised host cannot establish trust.

```sh
cd ~/Documents/ISM
work=$(mktemp -d)
crystal build ISM/Core/Repository/Runtime/Runtime.cr --release --link-flags="-fuse-ld=bfd -Wl,-z,relro,-z,now,-z,noexecstack -pie" -o "$work/reader"
set -euo pipefail
env -i /lib64/ld-linux-x86-64.so.2 --list "$work/reader" |
  awk '$2 == "=>" && $3 ~ /^\// {print $3} $1 ~ /^\// {print $1}' |
  sort -u | while read -r path; do
    printf '%s %s Automatic\n' "$(sha512sum "$path" | cut -d' ' -f1)" "$path"
  done > "$work/libraries"
cat "$work/libraries"
```

After reviewing the manifest, copy the verified public trust file into the current directory and install both files. Repeat the last command with each required port name.

```sh
sudo install -d -o root -g root -m 0755 /etc/ism/port-trust
sudo install -o root -g root -m 0644 "$work/libraries" /etc/ism/port-trust/libraries
sudo install -o root -g root -m 0644 ProgrammingTools-Main.trust /etc/ism/port-trust/
```

Before opening an HTTPS port, obtain its .trust file through an independently trusted channel. Compare the URL, both public keys, renewal and validity in seconds, network scope and minimum master commit with the provider. Install it under /etc/ism/port-trust using the registered port name. For example, ProgrammingTools-Main.trust is required for ism port open https://github.com/Fulgurance/ProgrammingTools-Main. See Finding software in the architecture guide for library setup. Local Git sources use committed master. Plain local directories use their staged development recipes. Neither local mode establishes provider authenticity.

The trust directory and files must be root-owned, free of symlinks and protected from group and other writes. Each port file contains one space-separated line. Use the exact HTTPS URL without a trailing .git, two different 64-digit hexadecimal Ed25519 public keys (publication then checkpoint), renewal seconds, validity seconds, public or one authorised private IPv4 address, and a 40-digit bootstrap commit. For example, 21600 86400 means renew every six hours and expire after one day. Use 0 for on-publication renewal. Unlimited requires the literal Unlimited in the administrator file, a signed validity of zero and confirmation on initial opening. Review changes independently before replacing any trust file. Keep your prior minimum commit unless you have verified a new one. No automatic key rotation, history reset or migration is performed.

Each libraries line lists a SHA-512 digest, an absolute library path and Automatic, Verity or Sealed. Automatic pins a descriptor for an existing SHA-512 fs-verity file or uses a sealed copy. Verity requires the kernel proof. Sealed requires memory seals and more memory. Both compare the approved file digest. The reader sees only the listed library names under /lib64. A digest mismatch stops the operation. After a legitimate library upgrade, inspect and regenerate the manifest before retrying. ISM never enables verity on a system library. Keep the loader and the complete dependency list, including the Crystal runtime libraries reported on your host.

The restricted Crystal downloader pins a resolved IPv4 address, checks the TLS hostname, rejects redirects and streams Git smart HTTP through a 64 KiB buffer. A separate offline Bubblewrap task uses Libgit2 to read a temporary bare object database. It receives a bounded pack and exports regular files only. A first open at the pinned revision uses shallow history. Changed heads request full history to prove ancestry. An unchanged source requests only the publication branch. Pack and output limits are 256 MiB, with at most 200,000 transmitted files of at most 16 MiB each. Large histories, IPv6-only hosts, credential prompts and unsupported Git transports cannot synchronise with this implementation.

A matching Git subtree allows reuse of a previously authenticated directory. ISM rechecks the complete staged SHA-512 inventory including modes and paths. This costs an additional scan. The port lock and Linux renameat2 exchange publish one validated directory at a time. Temporary packs and bare databases are discarded, leaving materialised recipe files for the catalogue. No persistent Git worktree or Git object cache is kept. Synchronisation starts with up to two workers, grows on success and halves on failure, with a ceiling of four and a processor limit. Authentication failures never select a weaker transport. A directory exchange does not make multiple repositories or separate keyring writes one durable transaction.

Run ism port synchronize to refresh open ports. A failed port keeps its last published snapshot. Successful ports can advance independently. ISM reports failed ports and returns a failure status. Check dependency resolution again before installing. An expired checkpoint blocks a new refresh. Existing verified files remain accessible. Ask the provider to renew, check the clock and retry. An unsigned existing remote checkout requires a fresh registration. Preserve local edits outside ISM before closing a port.

Run ism port search ProgrammingTools to inspect the publication signature, freshness protection, renewal interval and expiry. For example, a six-hour renewal can be overdue while its one-day checkpoint is still valid. Freshness describes the validity window, not the strength of the signature. Very high covers up to 1 day, high up to 7, moderate up to 30, limited up to 90 and low beyond 90. Unlimited has no expiry protection. A valid old release can be replayed on a fresh system.

Provider procedure for the Fulgurance repositories. Use a trusted workstation and keep the publication key offline between approvals. The separate update-ism-ports and publish-port tools use Bash, Python 3, Git and OpenSSL on the provider side. ISM clients use Crystal and native libraries. Run the following once in a fresh directory. Never overwrite existing signing keys or copy private keys to clients.

```sh
set -e
umask 077
keys="$HOME/.config/ism-port-signing"
mkdir -p "$HOME/.config"
mkdir "$keys"
openssl genpkey -algorithm ED25519 -out "$keys/publication.pem"
openssl pkey -in "$keys/publication.pem" -pubout -out "$keys/publication.pub"
openssl genpkey -algorithm ED25519 -out "$keys/checkpoint.pem"
update-ism-ports --dry-run
update-ism-ports --local-only
```

Review master and ism-publication on every affected repository. The second branch stores Publication.bin. Distribute only the verified public/*.trust files through a trusted channel. When ready, the provider runs update-ism-ports --push-only. Both branches must update atomically per repository. Earlier repositories can succeed before a later failure. The default invocation still commits and publishes. The --local-only option can commit all pending port edits. Review --dry-run first.

For automated renewal use a separate trusted provider checkout with the current approved heads, publication.pub and checkpoint.pem only. Set ISM_PORT_KEYS to its protected key directory. Run update-ism-ports --renew every six hours, then update-ism-ports --push-only only after success. Monitor failures before the 24-hour limit. No schedule is installed by ISM. Use --approve on the signing workstation before the longer approval expires (90 days or the validity interval, whichever is longer). Renewals cannot extend that expiry. Never give the renewal job the publication private key.

A provider may place two integers in a file named after the port under ISM_PORT_KEYS. For example, ProgrammingTools-Main.policy containing 604800 1209600 selects weekly renewal with two-week validity. A frequency of zero selects OnPublication. For unlimited validity use 0 0 and --approve-unlimited locally. Unlimited allows indefinite replay and still requires signatures. A compromised timer could refresh an older, still-approved revision for a client without a newer trusted anchor. Protect the local state, time source and independently distributed trust files. For a legitimate rewritten history stop and verify the new minimum revision out of band before deliberately re-registering on a fresh target.

When only software preferences change within one command, ISM can verify and read the same signed generation again. For example, changing an option can require a second dependency calculation. ISM applies the new option to the original inputs. A missing or different generation requires a fresh scan. An invalid signature stops the operation.

Catalogue format 4 includes a signed listing and the original declarations for records that require the full parser. This costs disk space but avoids reopening thousands of files during a settings refresh. A new command checks editable ports again because the signature alone cannot establish that those directories are unchanged. A writable load rebuilds an older authenticated format automatically. Resolve outstanding plans again after upgrading.

The planner caches up to 256 parsed version ranges per software history. It still evaluates the current candidates. With sufficient memory, it asks the Crystal garbage collector for a 32 MiB heap, rising to 64 MiB when the selected and queued entries together reach 350. The hint is capped at one sixteenth of available memory after cgroup limits. Finite process data or address limits, or unavailable memory readings, leave normal heap growth in control. This is a sizing hint, not a limit on total memory use.

ISM groups up to 16 records from the same port and file type into a Zstandard block. It checks the signature over the entire catalogue before reading the index, keeps one decompressed block at a time and loads provider records when needed. A change to one Zstd installer can reuse unchanged blocks. Adding a version can shift the later blocks in that group. A full rebuild follows a format change. Invalid signatures stop the operation.

Each fresh command that loads the catalogue checks the port files. The generation covers the directory inventory, version history, software records, installers, public keys, security maps, configuration descriptors, advisories, compilation policies, language choices and time zones. The installation task compares its generation with the approved plan. For example, a changed Bash policy requires a new plan. Cached provider names narrow the search. ISM still applies version, option, architecture and administrator constraints when selecting providers.

Synchronise Archivers-Main and Implementations-Main together. Zstd provides CatalogueCompression. For example, edit a local recipe in its original development folder, run ism port synchronize and resolve a new plan. ISM uses the staged copy. A local catalogue signature protects stored contents and does not establish trust in the original author.

```sh
ism software search ssh
```

**How to use it**

Search shows the query and match count. Read the port, name and version on the left and the installation status on the right. On narrow terminals the status can move to a separate line. Two Sshd matches can describe a group and an account. Try ism software Openssh show to inspect the available releases.

**Why ISM does this**

ISM keeps one local binary catalogue per target. Port changes refresh affected declarations. ISM hashes the live inputs and signs the catalogue with a dedicated Ed25519 key. It calculates versions from current options and policy. Complex declarations still use the parser.

**What to check**

ISM checks the signature before decoding. Sealed memory prevents writes to the mapped copy. Private memory costs a full copy and lacks kernel seals. Only recognised missing support allows that fallback. A failed check stops the request. A changed plan needs a new review.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/CatalogueData/CatalogueData.cr) · [Glossary](#glossary)

## Requests and settings

ISM chooses colours by context. For example, a path in a command example uses the argument colour. A settings path is purple and a security descriptor path is white. Implementation names are rose, compiler flags are orange and missing values are grey. Field names, spacing and column headings preserve the meaning without colour.

```sh
ism settings target setbuildjobs 4
```

**How to use it**

This asks the future system to use four build jobs. The host setting controls builds on the managing machine. Inspect the scope before you change it.

**Why ISM does this**

Pending target changes let you describe the system before its disk is ready. ISM can combine those requests with components and software in one plan.

**What to check**

Build jobs default to automatic. At each phase ISM checks CPU affinity, quota and available memory. It reserves 15% of total memory, bounded from 1 to 4 GiB. The larger of your per-job estimate and the port estimate applies. Use ism settings host setmemoryperjob 1536MiB to adjust it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/TargetPlan.cr) · [Glossary](#glossary)

## System choices

**Kernel publication and recovery**

ISM keeps `/boot/config-<release>` as the configuration used to build that release. For example, enabling Btrfs in the working .config prepares a future build. The change takes effect when you install and boot the rebuilt kernel. If the working file is missing, ISM can seed a new candidate from the authenticated installation. Pending edits still use the source tree.

At publication ISM compares the staged modules with the installed tree and checks the copied boot files. It signs the provider, release, a new installation identifier, SHA-512 digests of the image, configuration and System.map, and the module inventory with the installation key. During bootstrap handoff ISM verifies the records and signs them with the destination identity.

Before using installed settings, ISM verifies the record and checks the boot files and module tree. If the saved configuration is missing, ISM checks the open image again and passes the same descriptor to an isolated reader. A kernel without embedded settings can use /proc/config.gz only on the running root with the matching release. Every recovered configuration must match the signed digest and pass syntax checks.

The managing host needs Bubblewrap, libseccomp.so.2, zlib, libzstd.so.1, liblzma.so.5 and libbz2.so.1. The local Crystal task streams x86 bzImage payloads compressed with Zstandard, Gzip, XZ, LZMA or Bzip2 and can scan uncompressed ELF data. Legacy LZ4 and the kernel LZOP profile with Adler-32 require liblz4.so.1 and liblzo2.so.2 respectively. Unsupported formats stop extraction. Keep the authenticated configuration for these systems.

The task uses a private mount and network namespace, a system call filter, a 512 MiB address space limit and a ten-second alarm. The image limit is 128 MiB, decoded payload limit 256 MiB and configuration limit 4 MiB. It reads the complete payload before releasing output so a second configuration or late corruption cannot go unnoticed. The decoder retains history in memory and creates no temporary image.

A changed module, a corrupt stream or a signature mismatch stops recovery. For example, after adding an external driver, review the changed module tree before rebuilding. ISM refuses to sign stale files left by a previous build. Keep a bootable recovery option. This check runs during ISM operations and cannot enforce signatures at module load time or roll back an interrupted publication.

Existing kernels without a signed ISM record require manual review. Keep their boot entries and install a trusted kernel under a distinct release before relying on recovery. ISM does not automatically trust an old installation.

On Linux 7.4.0-5.cachyos1.fc45.x86_64, the release reader extracted a 301,084-byte configuration from a 17,794,048-byte Zstandard image in 177.6 ms with 74.5 MiB peak RSS. The restricted full-buffer prototype took 215.0 ms and 93.0 MiB. These are medians from 12 alternating runs per reader during other compilation work. They include process startup and filtering, and exclude Bubblewrap, task compilation and installation verification.

A separate warm-cache test of the four-thread inventory worker covered 6,652 regular files (193,722,746 bytes) in the same kernel’s module directory. The median of five runs was 146.9 ms. This measures inventory creation alone, excluding signing, namespace setup and kernel compilation.

```sh
ism component Language setDefault English/UK
```

**How to use it**

A component describes a system choice. Search its available values first. A preferred value becomes enabled when you set it as the default.

**Why ISM does this**

Minimum and maximum selection counts let the same action support single and multiple choices. setupall fills unconfigured entries and preserves explicit choices.

**What to check**

An unavailable default can stay unset until its provider arrives. Inspect the pending selection after opening or synchronising ports. Storage may require a choice you tried to disable.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/SetupAll/SetupAll.cr) · [Glossary](#glossary)

## Planning changes

Each security change identifies the protection separately from its setting. For example, a request to return from Strace to Automatic restores selection. The table compares the current and requested values before confirmation. Rendering a change does not apply it.

```sh
ism plan show
```

**How to use it**

Read the destination, proposed disk changes, settings, security changes and software list. Only proceed with ism plan resolve when the displayed consequences match your intent.

**Why ISM does this**

A combined plan lets ISM calculate requirements before the installation begins. A storage-only request can proceed without compiling software.

**What to check**

If storage changes would erase data, confirm the device independently and back up first. Plan cleanup removes unneeded software. It cannot cancel disk changes.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/Plan.cr) · [Glossary](#glossary)

## Storage and recovery

ISM displays no password characters or asterisks. Type the passphrase and press Enter. Ctrl+Z at a confidential prompt clears the unfinished value and stops ISM. After fg, enter the entire value again. Ctrl+C cancels the prompt. A suspended ordinary editor cancels its current entry on return.

Before changing input mode, ISM saves the terminal settings and waits for a temporary guard in a separate process group. The guard has no permanent service or executable. A system call filter permits only channel I/O, a limited set of terminal operations and exit. If the manager dies, the guard checks the foreground group, session and expected input mode before attempting restoration.

For example, a killed foreground disk prompt can leave echo off. The guard attempts restoration while the shell session still owns the terminal. It cannot guarantee restoration after session loss, simultaneous loss of both processes or a foreground change during restoration. Reconnect if necessary. In an affected shell, type stty sane and press Enter. Never type a secret into an uncertain prompt.

On a live system, mount an independent writable Ext4 or XFS partition at /mnt/recovery first. Run ism settings setrecoverypath /mnt/recovery. Use ism settings setrecoverypath Automatic to return to automatic selection. Confirm the path with ism settings show. The path is checked again at execution. An ordinary directory on the live root cannot substitute for a mounted recovery partition.

Automatic prefers the dedicated mount /run/ism/recovery and otherwise checks /var/lib/ism-storage. The location must use a writable direct block-backed Ext4 or XFS filesystem independent of the destination. Keep its directory and ancestors root-owned with no group or other write access. ISM checks mount identity and reserves a free-space margin of 16 MiB at checks. That margin does not guarantee space for the whole installation. Device-mapper, network and temporary recovery filesystems are excluded. A missing recovery drive stops publication.

StorageRecovery defaults to Automatic. Required needs a provisioned TPM. Without provisioning, Automatic stops unless you explicitly authorise a reduced fallback with ism security host StorageRecovery setFallback Reduced. This keeps signed records, but restoring the whole host can hide a rollback. A TPM error or an invalid signature always stops recovery. Enable Required with ism security host StorageRecovery setState Required.

Only for a disposable installation where losing recovery is acceptable, use ism security host StorageRecovery setState Disabled. Confirm each destructive plan separately. The journal stays under /run/ism-storage. A signed reference on the host prevents blind retries if session data disappears. Set the state back to Automatic before the next installation.

After interruption, use the same target path and recovery mount, inspect the disk with ism storage show and run ism plan resolve. ISM checks identities and asks before resuming. For example, a verified LUKS2 container is reopened with its disk passphrase. A power cut during formatting leaves uncertain evidence. Stop and investigate that disk. Never delete records to force a retry. Recovery cannot restore erased data.

Each target has a dedicated Ed25519 identity. ISM signs the target, sequence, prior event digest, operation and snapshot digest. The snapshot contains the active registration, layer requirements, pending layout, transaction and requested settings when present. ISM synchronises temporary files, atomically replaces each record and synchronises its directory. It verifies the candidate before publishing the head. Final registration publishes the new layout and clears the proposal and journal together. A missing link, an unfinished hardware publication or an invalid record requires investigation. Preserve the original media and host records.

Provision one dedicated, initialised 32-byte SHA-256 NV extend index per active recovery timeline outside ISM. On the managing host, /etc/ism/recovery-nv must be a root-owned regular file with mode 0600 containing its index, for example 0x01500017. The example is illustrative. Never reuse an occupied index. ISM checks the written owner-read and owner-write extend attributes, uses tpm2_nvreadpublic, tpm2_nvread and tpm2_nvextend through /dev/tpmrm0, and checks the resulting digest. Owner authorisation must work without passing a secret in arguments. ISM never provisions or clears the TPM. Only journal publications advance it. An ordinary observation makes no TPM write. Hardware protection depends on restricting TPM authorisation and access to the trusted host.

For a fresh live boot, retain the original TPM, select the same mount path and target, and use an independent recovery passphrase of at least 16 printable ASCII characters. Portable credentials require libsodium.so.26. The passphrase protects the recovery seed. Disk contents and recovery metadata are not encrypted by this option. Losing the host reference without TPM continuity requires independent investigation even with the correct passphrase.

ISM prepares a GPT identifier, LUKS2 UUID and identifiers for Ext4, Btrfs, XFS and swap before creation. Separate workers use Libfdisk and Libblkid to cross-check disk metadata. A grouped probe receives up to eight read-only descriptors. ISM rejects the complete batch on failure. Independent probes guard formatting. The cryptsetup utility still manages encrypted volumes and LVM commands check physical, group and logical volume identities on the selected device. A completed group can be reactivated. Incomplete group creation, changed identifiers, an active conflicting device, a changed device path and uncertain operations block resumption. Automatic sanitisation recovery is excluded.

The journal is bounded to 4,096 events per target and each file to 16 MiB. Keep enough space for successive snapshots. Old unsigned storage files are refused. Resolve existing work before switching versions. An external copy supplements the host records. On a temporary host keep a portable credential and a trusted TPM reference. Argon2id uses 64 MiB and three passes for credential protection. Host-only recovery cannot prove freshness after losing the host.

Press Ctrl+C once and wait for ISM to exit. For example, during partitioning ISM lets the current tool finish, checks the result where possible and stops before the next destructive step. Another Ctrl+C does not force a stop. If registration has started, ISM can finish it. Check the storage state before retrying. Cancellation cannot undo a disk write.

SIGINT, SIGTERM and SIGHUP request cancellation. ISM preserves the first signal and holds locks during cleanup. A verified checkpoint can be recorded before stopping. A busy step triggers a reminder after 30 seconds. If the machine loses power or ISM receives SIGKILL, cleanup may not run. Keep the journal and review the recovery decision with ism plan resolve.

ProcessIsolation uses the existing security settings. Required needs a trusted, writable cgroup v2 hierarchy with cgroup.kill for supervised operations. Automatic can use child supervision alone when group support is unavailable and the fallback permits Reduced. ISM reports the reduction. Disabled keeps child adoption, targeted signalling and storage cancellation active.

**Storage verification and isolation**

For storage inspection on the managing host, provide Libblkid 2.41 or newer in the 2.x series, libseccomp.so.2, setpriv, Bubblewrap and 14 exclusive subordinate IDs for ism in both /etc/subuid and /etc/subgid. Check for overlaps before extending a range. The volume probe uses offset 13. ISM compiles it locally on first use. Keep lsblk for device discovery.

Automatic mounts require private mount namespaces, the Linux descriptor-based mount API and unique statx mount IDs. Use a host with these features enabled and permission to create namespaces. ISM tests a private temporary mount and opens the requested filesystem contexts before writing a partition table. If these checks fail, correct the host setup and retry. ISM never retries through the mount command.

The host opens the block device read-only and passes its descriptor to an authenticated Crystal task. The task uses Libblkid safe probing with a system call filter, a 512 MiB address-space ceiling and a ten-second alarm. ISM compares the filesystem type and UUID with the plan and checks the declared size of Ext4, FAT and Btrfs against the kernel capacity. A filesystem may be smaller than its device. These checks establish consistency, not the authenticity or safety of disk contents.

ISM reads the current thread’s mountinfo and checks the mount namespace, unique mount ID, destination, flags and backing device. For Btrfs it compares the live filesystem ID with its single member in sysfs. Automatic reattachment supports plain Ext4, FAT and top-level single-device Btrfs partitions. ISM checks for duplicate UUIDs before and after confirmation. Cleanup runs in reverse order and retries busy mounts twice at 50 ms intervals. It never forces or lazily detaches a target. Avoid concurrent privileged mount changes because the final check and unmount are separate kernel operations.

An offline installation uses a private mount namespace on a dedicated thread. Once the chroot is ready, Prepare, Configure, Build and PrepareInstallation each get a fresh view of /run, /tmp, /dev/shm and /dev/pts. ISM keeps the parent device, proc and sys mounts within the transaction. Mount isolation alone does not isolate the underlying devices. The existing build isolation policy still applies.

A fresh namespace and temporary filesystems cost setup time and memory as files are written. The locally built probe uses disk space in the signed task cache. Direct kernel calls avoid launching mount, umount and findmnt. The restricted Libblkid task replaces the blkid command and keeps filesystem parsing outside the coordinator.

In a Linux 7.3.10 QEMU guest with two virtual CPUs and 1 GiB of RAM, a C prototype ran 1,000 bind and unmount cycles in 221 ms with the descriptor API and 36.96 s with external commands. These are medians of three runs per method. The prototype excludes ISM ownership checks, disk probing, task compilation and installation. Emulation amplifies process startup costs. Separately, a non-release Crystal harness using the ISM mount code took a median 761 ms for 100 /dev bind and checked unmount cycles across nine runs in three guest boots (548–1,588 ms). These tests ran alongside host builds. They include ownership checks and use a different workload, so the timings cannot be compared directly with the prototype.

```sh
ism storage show
```

**How to use it**

Identify the disk by its model, size and device identity. A mount point such as /mnt/ism is the directory through which the host reaches a filesystem.

**Why ISM does this**

Recording the expected storage helps ISM detect when a mount disappears. Otherwise a write could land in the underlying host directory. A saved proposal waits for resolution.

**What to check**

An interrupted operation can leave a partially changed disk. Follow the recovery prompt only after checking the actual layout. Clearing a record cannot restore erased data.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Storage/Transaction/Recovery.cr) · [Glossary](#glossary)

## Trusted downloads

In the GENERAL section of /var/ism/settings/Settings.inf on the managing host, downloadInactivityTimeout accepts Automatic or a positive whole number followed by s, m or h, up to 24h. Automatic allows 120 seconds without incoming data. For example, use 5m for a connection with long interruptions. A separate 30-second connection timeout still applies. There is no time limit for the whole archive.

Set minimumDownloadSpeed to Automatic, Disabled or a positive whole rate such as 4KiB/s. Units are B/s, KiB/s and MiB/s. Only an explicit rate can interrupt a progressing transfer for low speed. ISM checks it over active intervals of at least 30 seconds. An interrupted file can resume on a later run. Disabled keeps inactivity detection.

While the build waits for sources, ISM prioritises the whole set, including additions. It briefly stops reading future transfers and compares progress over intervals of at least half a second. A gain of 15% or more extends the pause by up to three seconds. For example, a mirror with a separate speed cap per connection can keep downloading the next archive when pausing it does not help. Buffered data can delay the effect. ISM keeps no speed history between runs.

Before starting transfers, ISM protects partial files in the current queue and removes older unused partial files first under storage pressure. The policy targets at most 15% of filesystem capacity for partial files and 10% free after reserving the current downloads. Active files take priority over these targets. A complete partial file still needs independent SHA-512 verification. A wrong digest stops installation.

```sh
ism security show sourceauthentication
```

**How to use it**

ISM verifies Mirror.bin at the HTTPS server root with Mirror.sig and the accepted Ed25519 key. A single signed generation covers sources and additions. Mirror.inf is a private inspection copy. It is never read by ISM.

**Why ISM does this**

Each record binds a filename, software identity or standalone marker, stored size and SHA-512. Every .tar.xz record also declares XZ compression, entry count, explicit and implicit directory counts, extracted bytes, largest file, maximum depth and counts of symbolic and hard links. Conflicting records stop preparation.

**What to check**

Publish the two root files and changed payloads together. Increment the generation and renew before the 90-day expiry. Check the public key independently on first use. A lower generation or different bytes at the same generation stop installation.

For example, a Bash build after GCC may reuse the root catalogue when the server confirms its ETag over HTTPS. ISM still fetches the signature, authenticates the bytes and applies generation and freshness checks. Without a usable ETag it requests the full catalogue. An invalid signature stops preparation.

Install libarchive.so.13, liblzma.so.5 with the multithreaded decoder (XZ 5.4 or newer) and a C.UTF-8 locale on the managing host. ISM compiles an independent Crystal task on demand. It receives an open cache file, switches to a private root and network namespace, drops privileges, verifies SHA-512 and checks the stream again while extracting. Missing isolation stops the task.

The task reads XZ through Liblzma and tar through Libarchive. It rejects duplicate paths, traversal, privileged metadata, special devices and absolute or escaping links. It creates regular files exclusively and defers links. The openat2 fallback uses exclusive no-follow opens inside the private root only on kernels without that call. Sparse holes count toward logical size. The measured inventory must match before the tree is handed to the installer.

Two archives from one package can unpack together. They share up to six decoder threads. Each decoder has a 256 MiB limit, separate from file inventories and other process memory. The space check counts logical bytes. Filesystem overhead and available inodes can still prevent extraction. The cost of checking both the input and the stream buys detection of changes during decoding.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Mirror/Catalogue.cr) · [Glossary](#glossary)

## Ordering builds

Automatic is the default for new Linker selections. Existing explicit choices remain in effect. Run ism component Linker setDefault Automatic to use package recommendations again. Review the change with ism plan show before running ism plan resolve.

ISM intersects the allowedLinkers lists that apply to each phase, pass and option. A bootstrap pass requires Bfd. For native builds an allowed administrator choice takes priority, followed by an eligible recommendedLinker, then the first permitted driver in Bfd, Lld, Mold, Wild order. With no matching list, the recipe keeps its own settings. An empty intersection or competing eligible recommendations stops planning.

For example, if a package recommends Wild and permits Mold, an explicit Mold selection wins. If a second rule permits only Bfd during staged installation and both lists allow it, ISM uses Bfd for that phase. Changing a recommendation alone leaves installed binaries in place.

Before recommending a linker for a new release, compare the same build targets with all permitted drivers. Check hardening, exported symbols, dependencies and runtime behaviour against Bfd. If the build ignores the selection or the evidence is inconclusive, omit the recommendation. ISM does no automatic performance profiling.

```sh
ism software Python show
```

**How to use it**

BUILDDEPENDENCIES lists tools needed to build a release. DEPENDENCIES lists requirements the installed program needs to keep. A library can appear in both.

**Why ISM does this**

Make may only be needed to compile a program. A linked library may also be needed every time it runs. Separate lists let cleanup distinguish these roles.

**What to check**

BUILDREQUIREMENTS can limit jobs by phase, pass or option. For example, maximumJobs of 1 in PrepareInstallation leaves Build parallel. A minimumMemory requirement must be met. Going above an estimate needs confirmation. Check the plan again if available memory changes.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/InstallationTask.cr) · [Glossary](#glossary)

## Building the first system

```sh
ism plan show
```

**How to use it**

The initial system needs a compiler before it can build its own tools. A pass is one intermediate build with its own requirements.

**Why ISM does this**

ISM tracks bootstrap stages and temporary installations so it can move from the cross toolchain into the target. Only the selected bootstrap release needs the intermediate passes.

**What to check**

An additional installed version does not automatically need a first pass. Check the selected version and stage when diagnosing a missing tool. Independently distributed bootstrap binaries are a separate project.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/Bootstrap.cr) · [Glossary](#glossary)

## Task generation

The command adopts orphaned descendants. A worker joins its assigned group before executing. For example, a download can finish while the FUSE process serving compilation analysis keeps running. Only command shutdown scans all remaining children. During ordinary shutdown ISM allows three seconds for cleanup before escalating. A protected storage step has no forced deadline.

Storage tools run in separate sessions. Sequential tools in one storage transaction can reuse a group after it is empty. Independent workers use separate groups. An installer runtime passes its group to nested tasks. Without groups, adopted descendants may remain until command shutdown. Group management uses kernel memory and extra system calls, without a new persistent service or on-disk task cache.

**Build identity**

Crystal runs a local helper during compilation. Install the Libgit2 development files first (on Fedora 45, sudo dnf install libgit2_1.9-devel). The helper checks only the project root. The installed command reads constants, so it needs neither Git history nor a network connection.

Source ID shows the first 24 hexadecimal digits of a SHA-512 digest over sorted project Crystal paths and their content hashes. It excludes compiler options and libraries. It helps compare sources and cannot authenticate an executable. Build from a trusted, stationary checkout.

**Executable validation**

ISM checks its own executable through /proc/self/exe before starting the command line. This catches build mistakes. It cannot prove that a replacement copy of ISM is trustworthy. Install the executable and matching sources from the same trusted build.

Use GNU ld.bfd for ISM and its tasks. Provide 14 exclusive subordinate user IDs and 14 exclusive subordinate group IDs for ism in /etc/subuid and /etc/subgid. The compiler uses offset 11 and the validator uses offset 12. Check for overlapping allocations before extending a range. The validator requires setpriv, Bubblewrap, user and network namespaces and libseccomp.so.2.

A bounded Crystal reader inspects x86-64 Little Endian ELF executables with a glibc or musl interpreter. It checks the entry point, load ranges, PIE flag, GNU RELRO coverage of the dynamic table, immediate binding and a non-executable stack. It rejects writable executable segments, text relocation flags, RPATH, RUNPATH and unsupported layouts. Limits include 512 MiB per executable, 128 program headers and 64 KiB of dynamic entries. Static executables are outside this profile.

The same reader checks the initial validator directly to avoid asking a program to validate itself. ISM builds the validator locally before acquiring the publication lock for another task. Every other new task passes a protected descriptor to a separate validator with a dedicated identity, private namespaces, read-only libraries, a system call allowlist, a 512 MiB address space limit and a ten-second alarm. This replaces readelf output parsing for task publication. General dependency inspection retains Libelf and its optional Readelf cross-check.

ISM compares the immutable copy with the compiler output digest before inspection and signs the validated content. A changed compiler, reference linker, build flags or source fingerprint changes the cache identity. A valid stale task can be regenerated. An invalid signature stops execution. During one build the installer stays pinned across Prepare, Configure, Build and PrepareInstallation. Each phase runs in its own process with a fresh descriptor. A later build checks the signed file again.

Sealed memory consumes RAM while an installer is pinned. When executable memory files are unavailable, ISM can use a private fs-verity file on compatible executable storage in /var/tmp. This costs additional writes, storage and verification time. ISM stops if neither protection works. A digest mismatch never selects an alternative.

A release build of the restricted Crystal validator checked eight E1.8.6 internal tasks (23,500,592 bytes) in 19.38 ms and five hardened installers (14,357,128 bytes) in 9.81 ms. The installers used GCC 15.2.0, LLVM 21.1.5, Qtbase 6.10.0, Bash 5.3 and Zlib 1.3.1 recipes. These are warm medians over 25 runs per group on an Intel Core i9-10980HK with Crystal 1.22.3 while a test VM was running. They include process startup and system call filtering. They exclude namespace setup, compilation, signing and installation. These measurements do not predict total build time.

```sh
crystal build Main.cr --release --link-flags="-fuse-ld=bfd -Wl,-z,relro,-z,now,-z,noexecstack -pie" -o ism
```

**How to use it**

Build from a trusted checkout as an ordinary user. Install the executable and matching source tree separately.

**Why ISM does this**

Install libarchive.so.13, liblzma.so.5 with the multithreaded decoder (XZ 5.4 or newer) and a C.UTF-8 locale on the managing host. ISM compiles an independent Crystal task on demand. It receives an open cache file, switches to a private root and network namespace, drops privileges, verifies SHA-512 and checks the stream again while extracting. Missing isolation stops the task.

**What to check**

Install CoreLibraries.cr and the matching ISM, Exception, LibC and LibCrypto directories under /usr/lib/ism. Keep them root-owned. Check PIE, full RELRO and non-executable stack permissions.

[Source](https://github.com/Fulgurance/ISM/blob/master/Main.cr) · [Glossary](#glossary)

## Workers and checkpoints

```sh
ism software Python showbuildenvironment
```

**How to use it**

A private socket carries a bounded plan to the locally built installation runtime. The supervisor handles protected operations. Separate tasks handle extraction, download, transfer, inventory, kernel recovery, hardening checks, ELF inspection and FUSE.

**Why ISM does this**

ISM reuses analysed permissions, checks cached installers early and checks the signature again before pinning an immutable installer for all phases. It publishes each completed executable and signature together. A runtime failure stops descendants. Committed entries and valid checkpoints survive interruption.

**What to check**

With both isolation controls and 13 exclusive IDs per range, ISM can prepare two installers ahead. It reserves one core and estimates 2 GiB per compiler after system and current work reserves. Limited resources reduce concurrency. Package installation stays sequential.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/InstallationRuntime/InstallationRuntime.cr) · [Glossary](#glossary)

## Verified build inputs

```sh
ism security host dependencyintegrity setImplementation fsverityimage
```

**How to use it**

Enable DependencyIntegrity first. ISM normally tries dm-verity, which needs Device Mapper, dmsetup and veritysetup. The example prefers fs-verity. ISM tests the cache filesystem with a temporary file. DmVerity needs a loop device. FsVerityImage tries direct EROFS first.

**Why ISM does this**

Both methods check blocks during reads. ISM signs the format, validates the mounted tree and binds the verified file. Direct and loop mounts can share one FsVerityImage. Separate formats consume separate cache space. Unexpected changes stop preparation.

**What to check**

DependencyPreverification reads each protected file or image before use in Required and Automatic modes. Disabled skips this scan. Unread damage may go undetected. Equivalent fallback can switch methods between builds when support is missing. ISM retains the replacement for the transaction while it remains usable.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/ImageMounts.cr) · [Glossary](#glossary) · [EROFS](https://docs.kernel.org/filesystems/erofs.html) · [Linux loop devices](https://man7.org/linux/man-pages/man4/loop.4.html) · [Linux fs-verity](https://docs.kernel.org/filesystems/fsverity.html)

## Security settings

Run ism security show ConfidentialMemory to inspect the mandatory layer. The host needs libsodium.so.26 for the default allocator, plus libseccomp.so.2 and Linux terminal support for interactive input. A missing guard or unsafe terminal stops input. The installation target and the running host have separate settings.

Automatic starts with Libsodium. For example, ism security host ConfidentialMemory setImplementation ProtectedMemory selects the experimental Linux allocator. Use ism security host ConfidentialMemory setImplementation Automatic to restore the default. ProtectedMemory uses guard pages and a checked boundary marker. It has less independent validation. Portable recovery cryptography still needs Libsodium.

Protected allocations exclude data pages from child inheritance and ordinary core dumps. Access is exclusive. Pages are inaccessible between uses, readable during consumption and writable during input. ISM clears and releases each buffer. A password, a signing seed and a derived recovery key each have their own lifetime. The selected method is recorded when a log session is active.

For example, ISM sends disk credentials through a pipe to cryptsetup. The kernel and external libraries control their own copies. A configuration value that must be written to a file enters the ordinary configuration editor after confirmation. This protection does not encrypt configuration files or prevent a compromised manager from changing page permissions.

```sh
ism security host
```

**How to use it**

Required stops the operation if ISM cannot provide the protection. Automatic follows the permitted fallback rules. Disabled skips an optional protection. Source authentication, installation signing and integrity checks stay mandatory.

**Why ISM does this**

Applying a profile copies its settings, including fallback rules. Later edits to the profile leave those copies intact. Use ism security show with a protection name for a description.

**What to check**

Host changes take effect after confirmation. Target changes wait for plan resolution. Use ism plan show to review them and ism security history Bash to inspect an earlier installation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/SecurityControls.cr) · [Glossary](#glossary)

## Command filtering

```sh
ism security show individualargumentrestrictions
```

**How to use it**

Basic filtering defaults to Automatic. Individual policies and their argument restrictions start disabled. Enable the parent control at least as strictly as the child. Check new permissions in the plan.

**Why ISM does this**

A policy can narrow socket domains or memory protections for one command. Make and Make.2 identify separate invocations. Internal limits still apply when basic filtering is active.

**What to check**

Use ism security syscall usage wait4 to inspect signed grants. A grant records permission. A trace records actual calls during one test and can miss other paths.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/CallFilter/Policy.cr) · [Glossary](#glossary)

## Publishing files

```sh
ism software Python showsecuritymap
```

**How to use it**

Installers prepare a temporary destination tree. The manager inspects the proposed files and applies ownership and permission rules before accepting them.

**Why ISM does this**

SecurityMap.inf describes publication requirements. Keeping publication separate gives ISM a point to check files produced by a worker before putting them on the target.

**What to check**

ISM uses libacl for ACLs and libselinux for direct labels. Policy lookup stays external. The ownership sweep pins each entry and skips protected mounts. Missing support can require setfacl, chcon or find with chown. These tools resolve paths again. Keep the target quiescent. Check the logged method. Application errors stop processing.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/Publication.cr) · [Glossary](#glossary)

## Preserving local edits

```sh
ism software Openssh showconfiguration
```

**How to use it**

Search for MaxAuthTries, inspect its history and review the proposed value. A managed default and an administrator choice can differ.

**Why ISM does this**

Tracking the original default lets ISM preserve an administrator edit when a provider supplies a new version. Configuration ownership also limits unrelated packages changing another package’s settings.

**What to check**

Resetting an explicit choice can change service behaviour. Check the review display before applying a change. Keep a working administrative session when testing access settings.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Software/Software.cr) · [Glossary](#glossary)

## Checking installed files

```sh
ism security verify
```

**How to use it**

Integrity.inf contains the file inventory under FILES. Installation evidence ties the inventory to the package identity and generation. Verification compares current resources with that evidence.

**Why ISM does this**

Separate installation and cache identities limit how keys are reused. A vulnerability audit instead checks known advisories. An unchanged package can still have a published vulnerability.

**What to check**

Investigate unexpected modifications before rebuilding consumers. Preserve logs and compare the expected version, file and ownership. Never accept a new baseline solely to silence a mismatch.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/Integrity.cr) · [Glossary](#glossary)

## Troubleshooting

```sh
ism security syscall show socket
```

**How to use it**

Start with the first failing phase and the log path ISM prints. Build helpers parse arguments directly. Shell expansion and automatic profile loading can no longer supply missing values.

**Why ISM does this**

Bubblewrap reports a child PID and exit status. ISM rejects incomplete success reports. A SIGSYS failure can indicate a policy denial. Status alone cannot identify the blocked call.

**What to check**

Check the command identifier and the active policy. Collect an authorised summary in an isolated test and review it before changing permissions. Never grant a call solely because it appeared in a trace.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Supervision.cr) · [Glossary](#glossary)

## Live compilation measurement

```sh
ism security host compilationmeasurement setState required
```

**How to use it**

Install the matching monitor on the host. Measurement starts disabled. Once enabled, ISM needs a working collector. By default it tries eBPF first and can try strace when a recognised feature is missing. A failed collector stops a running command.

**Why ISM does this**

Bubblewrap holds the command while the host assigns its private cgroup. The kernel counts calls with libbpf. The alternative reads numerical strace output in memory. Both track child processes. Neither changes active permissions.

**What to check**

Keep the host key private. The generator checks signatures, installer identity and context before combining records. Review the candidate by hand. Failed calls can be legitimate probes. The trace covers only paths exercised during the build.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Measurement/Measurement.cr) · [Glossary](#glossary)

## Isolated compilation analysis

```sh
ism tools detectCompilationPolicy Yajl
```

**How to use it**

Run ism security host compilationanalysis setState required first. Install and verify dependencies in advance. Detection measures a temporary build. Test enforces the proposed policy. Both inspect staged files and discard them.

**Why ISM does this**

Use withOption=Pass1 for a declared pass. Use withEachOption to test the baseline and vary one option at a time. For a specific combination, repeat withOption in a single build. Review the count before confirming a series.

**What to check**

Find the signed session with showCompilationPolicyHistory. Run ism tools generateCompilationPolicy Yajl in an empty directory. Review CompilationPolicy.inf and test it explicitly. A successful run covers only the paths exercised.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/CompilationAnalysis.cr) · [Glossary](#glossary)

## Choosing a fallback

Locking is required by default. A global Reduced policy does not authorise unlocked memory. Only ism security host ConfidentialMemory setFallback Reduced allows this exception. Unlocked pages may reach swap. Interactive secrets require confirmation and signing operations report reduced protection. Restore the stricter policy with ism security host ConfidentialMemory setFallback Equivalent. Protection or integrity errors stop the operation.

For example, ism security host ConfidentialMemory addAlternative ProtectedMemory allows the native allocator if the preferred library cannot be loaded and fallback is permitted. This does not authorise unlocked memory. Removing this alternative prevents that automatic switch.

```sh
ism security host compilationmeasurement setFallback equivalent
```

**How to use it**

Equivalent is the default. If eBPF lacks a required kernel feature, ISM can try strace for the same call and argument counts. Disabled prevents a switch. Neither setting turns measurement on.

**Why ISM does this**

ISM compares the guarantees each method can provide. Required preserves every guarantee. For an Automatic protection, Reduced lets ISM consider a weaker method where one exists.

**What to check**

Only a recognised capability gap permits another method. Invalid signatures, changed files and unexpected errors stop preparation. If no permitted method works, check the reported prerequisite before retrying.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Security/Resolution/Resolution.cr) · [Glossary](#glossary)

## Individual protected files

```sh
ism security host dependencyintegrity setImplementation fsverityfiles
```

**How to use it**

First enable filesystem isolation. Set dependency integrity to Automatic and its fallback to Reduced. Use this method if your cache supports fs-verity and immutable flags. No image or loop device is needed.

**Why ISM does this**

FsVerityFiles verifies regular files on reads and seals each tree separately. VerifiedCopy checks the private tree before use and before installation. It uses immutable flags where supported. Temporary changes between checks can escape detection.

**What to check**

Required excludes both methods. Paths and metadata lack continuous authentication. Copying and hashing cost time. Budget uncompressed disk space per tree. Memory-backed work areas may use RAM or swap. Peak usage varies by build. Invalid evidence stops the operation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/DependencyView.cr) · [Glossary](#glossary)

## Security tools in the plan

```sh
ism security target dependencyintegrity addAlternative dmverity
```

**How to use it**

For a target using FsVerityImage, add DmVerity as a standby and check ism plan show. Both need an image builder and ELF inspection. Only DmVerity needs Device Mapper and veritysetup.

**Why ISM does this**

Implementations-Main supplies kernel requirements for each planned method and attachment. ISM tries the preferred method first. With setAttachment filebacked alone, loop devices are prohibited and only FsVerityImage can mount an image. Use setAttachment automatic to reset.

**What to check**

The running host needs its own tools. Target software cannot supply the host build. Target support stays unverified until ISM can check it there. Removing a standby request does not uninstall a package.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/Plan.cr) · [Glossary](#glossary)

## Defaults and exceptions

```sh
ism security target dependencyintegrity setFallback inherit
```

**How to use it**

Suppose the target default is Equivalent. An explicit Equivalent rule stays fixed even after the default changes. Inherit removes that exception so future changes to the target default apply here too.

**Why ISM does this**

Use ism security target setFallback disabled to prevent switching for protections following that default. A protection with its own fallback keeps its exception. Host preferences stay separate.

**What to check**

To clear all target fallback exceptions, run ism security target resetFallback. This restores Equivalent and clears an incompatible reduced preference. Review the pending changes before resolving the plan.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/ProtectionSettings.cr) · [Glossary](#glossary)

## Dependency image formats

```sh
ism security host dependencyintegrity setFormat automatic
```

**How to use it**

Automatic tries EROFS first and SquashFS second. To reverse the order, use setFormat squashfs followed by addFormat erofs. Use target to stage changes. Profiles retain the order. Check ism plan show for providers and kernel requirements.

**Why ISM does this**

SquashFS needs a loop device and cannot preserve POSIX access rules. ISM skips it for those selections. Before cache publication, ISM verifies paths, contents, ownership, restricted modes, attributes and links. Unexpected differences stop the build.

**What to check**

Local medians for 837 files, four workers and Zstandard level 3. EROFS took 0.94 s for 25.96 MiB at 64.85 MiB peak RSS. SquashFS took 0.09 s for 22.98 MiB at 71.82 MiB peak RSS. These figures cover the builder only. Both formats need verity for continuous protection.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/DependencyInventory.cr) · [Glossary](#glossary)

## Authenticated FUSE

```sh
ism security host dependencyintegrity setImplementation authenticatedfuse
```

**How to use it**

Reserve 13 exclusive subordinate IDs per range. Set filesystem isolation to Required, dependency integrity to Automatic and its fallback to Reduced. Leave KernelDependencyVerification on Automatic. Required excludes this method.

**Why ISM does this**

A fresh worker serves each phase from one signed container. ISM checks the inventory and salted SHA-512 tree. Each 64 KiB block is checked before delivery. This requires libfuse, seccomp and Linux FUSE. No loop device or OverlayFS is needed.

**What to check**

Verification relies on userspace. Worker failure blocks publication. Extended attributes and ACLs are unsupported. Fresh mounts repeat work. Allow uncompressed disk space and RAM for metadata, cached pages and two copies of the hash table.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/FuseMount.cr) · [Glossary](#glossary)

## Restricted ELF inspection

```sh
ism security host elfinspection setImplementation libelf
```

**How to use it**

Reserve 14 exclusive subordinate user and group IDs for internal tasks including storage inspection. Use libelf.so.1 and libseccomp. Check the host before installing the target.

**Why ISM does this**

A new process checks each binary. ISM records hardening properties in version 5 installation records. Older records are incompatible. A native reader checks glibc caches. Only cache updates still need ldconfig in native mode.

**What to check**

Readelf adds a cross-check, startup time and temporary memory. Prepare the isolated tools directory before adding it as an alternative. Allow memory for a snapshot and its working copy. A failed inspection stops the operation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Elf/Inspection/Inspection.cr) · [Glossary](#glossary)

## Private workspaces

```sh
ism security host workspaceintegrity
```

**How to use it**

Each attempt gets a private workspace. Use buildPath for outputs and inSourceBuildPath for a writable source copy. Keep sourcePath unchanged after preparation. A hard link from the source tree to another workspace directory is rejected.

**Why ISM does this**

ISM signs an inventory with a digest for each top-level branch folded into one root. The worker hashes the bytes it sends to Libarchive. It checks the full inventory against the handoff. ISM rereads the Zstandard archive and verifies the restored tree on resume.

**What to check**

Keep compilationCheckpoints true for recovery. No duration threshold applies. Authentication errors stop the build. Three local saves of the GCC source tree had a median of 13.18 s versus 12.06 s before. CPU time fell from 20.91 to 17.27 s. Peak process memory grew from 10.8 to 14 MiB. See the README for test limits.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Software/Workspace.cr) · [Glossary](#glossary)

## Security defaults

Use `ism security show` with a protection name to read its description. The first three protections and ElfInspection are mandatory. The fallback default is Equivalent.

| Protection | Default | Purpose |
| --- | --- | --- |
| SourceAuthentication | Required | Authenticate the catalogue and verify SHA-512 before extraction. |
| InstallationSigning | Required | Sign installation evidence, including the recorded protections. |
| IntegrityChecks | Required | Authenticate installed records and verify selected resources. Use ism security verify for a full live check. |
| DependencyIntegrity | Disabled | Verify a dependency image or an authorised selection of files. AuthenticatedFuse, FsVerityFiles and VerifiedCopy offer reduced protection. |
| DependencyPreverification | Required | Read each protected image or file selection before use. Inactive for private copies and when dependency integrity is disabled. |
| VulnerabilityChecks | Automatic | Use available advisories for dependency choices and patch review. Report missing coverage. |
| CatalogueFreshness | Required | Require unexpired metadata. Automatic also refreshes and rejects expired metadata. Disabled permits expired signed catalogues with a warning. |
| FilesystemIsolation | Disabled | Use the verified dependency view for build commands. Without images ISM prepares private verified copies. |
| ProcessIsolation | Disabled | Use private PID, IPC and hostname namespaces for build commands and separate subordinate IDs for recipe phases. |
| NetworkIsolation | Required | Keep build commands off the external network. |
| ResourceRestrictions | Disabled | Use prlimit to cap processes per build UID at 4,096 and prevent core dumps. |
| SystemCallFiltering | Automatic | Probe Linux seccomp support before building. Restrict recipe workers and build commands. |
| IndividualCompilationPolicies | Disabled | Narrow the permitted calls for each external command with a reviewed CompilationPolicy.inf. |
| IndividualArgumentRestrictions | Disabled | Apply a command's narrower socket and memory limits. Requires individual compilation policies. |
| CompilationAnalysis | Disabled | Allow dedicated temporary policy builds with mandatory isolation and measurement. |
| CompilationMeasurement | Disabled | Count calls during external build commands. When enabled, measurement needs a working collector. |
| KernelDependencyVerification | Automatic | Require kernel checks or permit authorised userspace methods. Inactive when dependency integrity is disabled. |
| WorkspaceIntegrity | Automatic | Verify signed workspace inventories between compilation phases. |
| ElfInspection | Required | Inspect each binary in isolation. Libelf is preferred. Readelf requires a separate tools directory. |

## Glossary

**Host** — The machine running ISM.

**Port** — A repository containing software recipes and metadata.

**Target** — The system receiving the changes.

**Component** — A configurable system feature with one or more choices.

**Plan** — The changes ISM proposes to apply together.

**Mount point** — The directory where a filesystem becomes accessible.

**Catalogue** — A signed index describing available source files.

**Dependency** — Another package needed to build or run software.

**Bootstrap** — The sequence that builds the first working system.

**Task** — A generated program coordinating installation steps.

**Worker** — A process that runs an installer phase.

**Image** — A filesystem stored as a file for controlled access.

**Profile** — A saved set of security choices.

**Policy** — Rules limiting which operations a process may request.

**Staged path** — The temporary destination for files before publication.

**Configuration** — Settings managed by a package, component or administrator.

**Integrity** — Agreement between actual files and trusted records.

**Log** — A record of actions and failures from one run.

**Measurement** — Counts of calls observed while a command ran.

**Analysis** — A temporary build that never publishes its output.

**Fallback** — A permitted alternative when the first method cannot run.

**Protected files** — Files checked by Linux on each read, with a signed directory inventory.

**Implementation** — The method ISM uses to provide a protection.

**Inheritance** — Following the scope default until you set an exception.

**Image format** — The layout used to store a compressed dependency tree.

**FUSE worker** — An isolated process that checks and serves dependency files to the kernel.

**ELF inspection** — A check of the libraries, symbol versions and security properties of an executable or shared library.

**Working copy** — A writable copy made on demand from prepared sources, private to one build attempt.
