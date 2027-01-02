# Command reference

Explore 198 commands and menus. Choose a section to see examples and shortcuts.

[Glossary](#glossary)

Replace bracketed fields with your own values. Each command includes an example. The shortcut replaces the final action. Run examples individually and check the disk before resolving a storage plan.

## Versions

### version (-v)

Show and manage the ISM version.

`ism version [command]`

```sh
ism version show
```

Check the installed version before following instructions for another branch.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Version/Version.cr) · [Glossary](#glossary)

### version show (-s)

Display the current ism version.

`ism version show`

```sh
ism version show
```

Check the installed version before following instructions for another branch.

**Reading the build identity**

Run ism version show to identify the build. Revision is the commit at compilation. Local changes means the checkout had edits or untracked files. Snapshot appears only for an exact tag on a clean checkout.

For example, building on master and then switching your checkout to another branch leaves the installed command reporting master until you rebuild. Without usable Git metadata at build time, only Source ID appears.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Version/Show/Show.cr) · [Glossary](#glossary)

### version switch (-sw)

Switch to a Git revision and rebuild ism.

`ism version switch [revision]`

```sh
ism version switch master
```

Save your work first. This command builds Main.cr alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Version/Switch/Switch.cr) · [Glossary](#glossary)

## Finding software

### software (-so)

Install, configure, and remove software.

`ism software [command]`

```sh
ism software search python
```

Search first. Use the full name and version when several entries match.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Software.cr) · [Glossary](#glossary)

### software search (-se)

Search for software by its full or partial name.

`ism software search [softwarename]`

```sh
ism software search ssh
```

The first line shows the query and match count. Each match lists its port, name and version. The status on the right refers to the current target.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Search/Search.cr) · [Glossary](#glossary)

### software show (-s)

Show versions, build options and local patches.

`ism software [name] show`

```sh
ism software Openssh show
```

The Versions section shows installed releases in green. Built with lists options for the installed release. Build options describes the selected recipe. Search first. Use the full name and version when several entries match.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Show/Show.cr) · [Glossary](#glossary)

## Version exclusions

### software blacklist (-bl)

Prevent installation of a software or one exact version.

`ism software blacklist [name]`

```sh
ism software blacklist Python-3.13.0
```

Review the blacklist after changing it. An excluded version may be needed by another package.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Blacklist/Blacklist.cr) · [Glossary](#glossary)

### software unblacklist (-ubl)

Remove the blacklist rule for this name or exact version.

`ism software unblacklist [name]`

```sh
ism software unblacklist Python-3.13.0
```

Review the blacklist after changing it. An excluded version may be needed by another package.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Unblacklist/Unblacklist.cr) · [Glossary](#glossary)

### software showblacklist (-sbl)

List blocked software and versions.

`ism software showblacklist`

```sh
ism software showblacklist
```

Review the blacklist after changing it. An excluded version may be needed by another package.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowBlacklist/ShowBlacklist.cr) · [Glossary](#glossary)

## Dependency choices

### software adddependency (-ad)

Require additional software locally for every release or one version.

`ism software [name] adddependency [dependency]`

```sh
ism software Firefox adddependency Libxml2
```

A local rule can affect every version. Specify a version to limit its scope.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/AddDependency/AddDependency.cr) · [Glossary](#glossary)

### software removedependency (-rd)

Remove a local dependency without uninstalling software.

`ism software [name] removedependency [dependency]`

```sh
ism software Firefox removedependency Libxml2
```

A local rule can affect every version. Specify a version to limit its scope.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/RemoveDependency/RemoveDependency.cr) · [Glossary](#glossary)

### software excludedependency (-ed)

Skip a mandatory port dependency for this software or release. This can break builds or installed software.

`ism software [name] excludedependency [dependency]`

```sh
ism software Libreoffice excludedependency Postgresql
```

A local rule can affect every version. Specify a version to limit its scope.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ExcludeDependency/ExcludeDependency.cr) · [Glossary](#glossary)

### software restoredependency (-rsd)

Remove a local exclusion in the same scope where it was created.

`ism software [name] restoredependency [dependency]`

```sh
ism software Libreoffice restoredependency Postgresql
```

A local rule can affect every version. Specify a version to limit its scope.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/RestoreDependency/RestoreDependency.cr) · [Glossary](#glossary)

### software showexcludeddependencies (-sed)

List locally excluded port dependencies by release and scope.

`ism software [name] showexcludeddependencies`

```sh
ism software Libreoffice showexcludeddependencies
```

A local rule can affect every version. Specify a version to limit its scope.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowExcludedDependencies/ShowExcludedDependencies.cr) · [Glossary](#glossary)

### software showadditionaldependencies (-sad)

List local dependencies and their scope.

`ism software [name] showadditionaldependencies`

```sh
ism software Firefox showadditionaldependencies
```

A local rule can affect every version. Specify a version to limit its scope.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowAdditionalDependencies/ShowAdditionalDependencies.cr) · [Glossary](#glossary)

## Build environment

### software setbuildvariable (-sbv)

Set a build variable for this software or version.

`ism software [name] setbuildvariable [variable] [value]`

```sh
ism software Python setbuildvariable CFLAGS "-O2 -pipe"
```

Inspect existing flags first. Quoting keeps spaces inside one argument.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/SetBuildVariable/SetBuildVariable.cr) · [Glossary](#glossary)

### software unsetbuildvariable (-ubv)

Remove one override and inherit the previous value.

`ism software [name] unsetbuildvariable [variable]`

```sh
ism software Python unsetbuildvariable CFLAGS
```

Inspect existing flags first. Quoting keeps spaces inside one argument.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/UnsetBuildVariable/UnsetBuildVariable.cr) · [Glossary](#glossary)

### software showbuildenvironment (-sbe)

Show build variables and where each value comes from.

`ism software [name] showbuildenvironment`

```sh
ism software Python showbuildenvironment
```

Inspect existing flags first. Quoting keeps spaces inside one argument.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowBuildEnvironment/ShowBuildEnvironment.cr) · [Glossary](#glossary)

### software resetbuildenvironment (-rbe)

Clear all build variables at the selected scope.

`ism software [name] resetbuildenvironment`

```sh
ism software Python resetbuildenvironment
```

Inspect existing flags first. Quoting keeps spaces inside one argument.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ResetBuildEnvironment/ResetBuildEnvironment.cr) · [Glossary](#glossary)

## Software inspections

### software showpatches (-sp)

Show patch details and installation records. A name alone selects the latest available version.

`ism software showpatches [softwarename]`

```sh
ism software showpatches Python
```

Check the exact release. Different versions can have different security records.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowPatches/ShowPatches.cr) · [Glossary](#glossary)

### software showvulnerabilities (-sv)

Show advisories for a software name or version.

`ism software [softwarename] showvulnerabilities`

```sh
ism software Python-3.13.0 showvulnerabilities
```

Check the exact release. Different versions can have different security records.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowVulnerabilities/ShowVulnerabilities.cr) · [Glossary](#glossary)

### software showsecuritymap (-ssm)

Read the user before the colon and the group after it. For example, root:ism assigns ownership to root and the ism group. The paths below each descriptor share its rules.

Display the security map for a software name or version.

`ism software [softwarename] showsecuritymap`

```sh
ism software Python showsecuritymap
```

Check the exact release. Different versions can have different security records.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowSecurityMap/ShowSecurityMap.cr) · [Glossary](#glossary)

## Configuration

### software showconfiguration (-shc)

Display settings for the installed software.

`ism software [softwarename] showconfiguration`

```sh
ism software Openssh showconfiguration
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowConfiguration/ShowConfiguration.cr) · [Glossary](#glossary)

### software searchconfiguration (-sec)

For example, a search for MaxAuthTries in sshd_config shows global settings before the first Match block. A value inside Match User alice belongs to that block and falls outside this search.

Find configuration by software, file, keyword or description.

`ism software [optional software] searchconfiguration [query]`

```sh
ism software Openssh searchconfiguration MaxAuthTries
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/SearchConfiguration/SearchConfiguration.cr) · [Glossary](#glossary)

### software showconfigurationhistory (-sch)

Show recorded configuration changes.

`ism software [optional software] showconfigurationhistory [all or keyword]`

```sh
ism software Openssh showconfigurationhistory MaxAuthTries
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ShowConfigurationHistory/ShowConfigurationHistory.cr) · [Glossary](#glossary)

### software reviewconfiguration (-rc)

Acknowledge a change without modifying the configuration.

`ism software [softwarename] reviewconfiguration [keyword]`

```sh
ism software Openssh reviewconfiguration MaxAuthTries
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ReviewConfiguration/ReviewConfiguration.cr) · [Glossary](#glossary)

### software setconfiguration (-stc)

Set a validated value. Omit the value to enter it interactively. Secrets require hidden input.

`ism software [softwarename] setconfiguration [keyword] [value]`

```sh
ism software Openssh setconfiguration MaxAuthTries 5
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/SetConfiguration/SetConfiguration.cr) · [Glossary](#glossary)

### software resetconfiguration (-rsc)

Restore the declared default or remove the explicit setting.

`ism software [softwarename] resetconfiguration [keyword]`

```sh
ism software Openssh resetconfiguration MaxAuthTries
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/ResetConfiguration/ResetConfiguration.cr) · [Glossary](#glossary)

### software editconfiguration (-edc)

ISM displays no password characters or asterisks. Type the passphrase and press Enter. Ctrl+Z at a confidential prompt clears the unfinished value and stops ISM. After fg, enter the entire value again. Ctrl+C cancels the prompt. A suspended ordinary editor cancels its current entry on return.

For example, ISM sends disk credentials through a pipe to cryptsetup. The kernel and external libraries control their own copies. A configuration value that must be written to a file enters the ordinary configuration editor after confirmation. This protection does not encrypt configuration files or prevent a compromised manager from changing page permissions.

Edit multiple settings interactively and review them before saving.

`ism software [softwarename] editconfiguration`

```sh
ism software Openssh editconfiguration
```

Review the current value and its history before editing a service setting.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/EditConfiguration/EditConfiguration.cr) · [Glossary](#glossary)

## Installation and updates

### software update (-u)

Review available updates for installed software and confirm the installation plan.

`ism software update [name] ...`

```sh
ism software update Python
```

Review the affected packages and versions before confirming.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Update/Update.cr) · [Glossary](#glossary)

### software install (-i)

While the build waits for sources, ISM prioritises the whole set, including additions. It briefly stops reading future transfers and compares progress over intervals of at least half a second. A gain of 15% or more extends the pause by up to three seconds. For example, a mirror with a separate speed cap per connection can keep downloading the next archive when pausing it does not help. Buffered data can delay the effect. ISM keeps no speed history between runs.

Before starting transfers, ISM protects partial files in the current queue and removes older unused partial files first under storage pressure. The policy targets at most 15% of filesystem capacity for partial files and 10% free after reserving the current downloads. Active files take priority over these targets. A complete partial file still needs independent SHA-512 verification. A wrong digest stops installation.

The command adopts orphaned descendants. A worker joins its assigned group before executing. For example, a download can finish while the FUSE process serving compilation analysis keeps running. Only command shutdown scans all remaining children. During ordinary shutdown ISM allows three seconds for cleanup before escalating. A protected storage step has no forced deadline.

Install software and retain explicit requests in the plan.

**If installer validation stops**

Use GNU ld.bfd for ISM and its tasks. Provide 14 exclusive subordinate user IDs and 14 exclusive subordinate group IDs for ism in /etc/subuid and /etc/subgid. The compiler uses offset 11 and the validator uses offset 12. Check for overlapping allocations before extending a range. The validator requires setpriv, Bubblewrap, user and network namespaces and libseccomp.so.2.

For example, an installer linked with a temporary library search path fails validation before signing. Rebuild ISM with the documented flags, check the host prerequisites and install the matching sources under /usr/lib/ism. Investigate signature failures before retrying. Changing the software linker cannot disable these checks.

`ism software install [softwarename] ...`

```sh
ism software install Python
```

ISM can prepare two installers ahead. It installs packages in order and checks cached installers again at launch.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Install/Install.cr) · [Glossary](#glossary)

### software installtemporary (-it)

Install without retaining a new request. Plan cleanup may remove unused software.

`ism software installtemporary [softwarename] ...`

```sh
ism software installtemporary Python
```

Cleanup may remove a temporary installation when other software no longer needs it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/InstallTemporary/InstallTemporary.cr) · [Glossary](#glossary)

### software installwithoutcheckpoint (-iwc)

Start requested builds fresh without saving a checkpoint for them.

`ism software installwithoutcheckpoint [softwarename] ...`

```sh
ism software installwithoutcheckpoint Python
```

Dependencies keep their normal checkpoint settings. Use rebuild to allow a new checkpoint for installed software.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/InstallWithoutCheckpoint/InstallWithoutCheckpoint.cr) · [Glossary](#glossary)

### software uninstall (-ui)

Remove one or more installed softwares. Specify a version to select it explicitly.

`ism software uninstall [softwarename] ...`

```sh
ism software uninstall Python
```

Review the affected packages and versions before confirming.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Uninstall/Uninstall.cr) · [Glossary](#glossary)

### software rebuild (-r)

Rebuild installed software without changing explicit requests.

`ism software rebuild [name] ...`

```sh
ism software rebuild Firefox
```

Start fresh. ISM may save a replacement checkpoint when compilationCheckpoints is true.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/Rebuild/Rebuild.cr) · [Glossary](#glossary)

## Options and patches

### software selectdependency (-sd)

Select one of the mutually exclusive dependencies.

`ism software [softwarename] selectdependency [dependencyname]`

```sh
ism software Example selectdependency OpenSSL
```

Illustrative recipe only. Replace Example and OpenSSL with a real package and one of its declared alternatives.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/SelectDependency/SelectDependency.cr) · [Glossary](#glossary)

### software enableoption (-eo)

Enable a software option.

`ism software [softwarename] enableoption [optionname]`

```sh
ism software Python enableoption Sqlite
```

Use a choice listed by the port. Check the next plan for changes to dependencies.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/EnableOption/EnableOption.cr) · [Glossary](#glossary)

### software disableoption (-do)

Disable a software option.

`ism software [softwarename] disableoption [optionname]`

```sh
ism software Python disableoption Sqlite
```

Use a choice listed by the port. Check the next plan for changes to dependencies.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/DisableOption/DisableOption.cr) · [Glossary](#glossary)

### software addpatch (-ap)

Add a local .patch file and its matching .inf descriptor for this version.

`ism software [softwarename-version] addpatch [patchpath]`

```sh
ism software Python-3.13.0 addpatch ./Fix.patch
```

Use a choice listed by the port. Check the next plan for changes to dependencies.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/AddPatch/AddPatch.cr) · [Glossary](#glossary)

### software deletepatch (-dp)

Remove a local patch and its descriptor for this version.

`ism software [softwarename-version] deletepatch [patchname]`

```sh
ism software Python-3.13.0 deletepatch Fix.patch
```

Use a choice listed by the port. Check the next plan for changes to dependencies.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Software/DeletePatch/DeletePatch.cr) · [Glossary](#glossary)

## Plans

### plan (-pl)

Review and apply changes to your system.

`ism plan [command]`

```sh
ism plan show
```

Check pending storage and software changes together before confirming.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Plan/Plan.cr) · [Glossary](#glossary)

### plan show (-s)

Compare selected and applied components.

`ism plan show`

```sh
ism plan show
```

Check pending storage and software changes together before confirming.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Plan/Show/Show.cr) · [Glossary](#glossary)

### plan resolve (-r)

ISM displays no password characters or asterisks. Type the passphrase and press Enter. Ctrl+Z at a confidential prompt clears the unfinished value and stops ISM. After fg, enter the entire value again. Ctrl+C cancels the prompt. A suspended ordinary editor cancels its current entry on return.

For example, a killed foreground disk prompt can leave echo off. The guard attempts restoration while the shell session still owns the terminal. It cannot guarantee restoration after session loss, simultaneous loss of both processes or a foreground change during restoration. Reconnect if necessary. In an affected shell, type stty sane and press Enter. Never type a secret into an uncertain prompt.

After interruption, use the same target path and recovery mount, inspect the disk with ism storage show and run ism plan resolve. ISM checks identities and asks before resuming. For example, a verified LUKS2 container is reopened with its disk passphrase. A power cut during formatting leaves uncertain evidence. Stop and investigate that disk. Never delete records to force a retry. Recovery cannot restore erased data.

For a fresh live boot, retain the original TPM, select the same mount path and target, and use an independent recovery passphrase of at least 16 printable ASCII characters. Portable credentials require libsodium.so.26. The passphrase protects the recovery seed. Disk contents and recovery metadata are not encrypted by this option. Losing the host reference without TPM continuity requires independent investigation even with the correct passphrase.

SIGINT, SIGTERM and SIGHUP request cancellation. ISM preserves the first signal and holds locks during cleanup. A verified checkpoint can be recorded before stopping. A busy step triggers a reminder after 30 seconds. If the machine loses power or ISM receives SIGKILL, cleanup may not run. Keep the journal and review the recovery decision with ism plan resolve.

Review each affected version separately. For example, the same advisory may have different fixes for two Python releases. Accepting the warning covers this plan only. Check the continuous list and totals before confirming installation.

Apply the selected configuration.

`ism plan resolve`

```sh
ism plan resolve
```

This can apply destructive disk changes. Confirm the disk identity and backups first.

ISM verifies Mirror.bin at the HTTPS server root with Mirror.sig and the accepted Ed25519 key. A single signed generation covers sources and additions. Mirror.inf is a private inspection copy. It is never read by ISM. For example, a Bash build after GCC may reuse the root catalogue when the server confirms its ETag over HTTPS. ISM still fetches the signature, authenticates the bytes and applies generation and freshness checks. Without a usable ETag it requests the full catalogue. An invalid signature stops preparation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Plan/Resolve/Resolve.cr) · [Glossary](#glossary)

### plan update (-u)

Apply changes and update installed software.

`ism plan update`

```sh
ism plan update
```

Check pending storage and software changes together before confirming.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Plan/Update/Update.cr) · [Glossary](#glossary)

### plan clean (-c)

Review and remove unneeded software.

`ism plan clean`

```sh
ism plan clean
```

Cleanup can remove unused build tools. Pending storage requests remain separate.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Plan/Clean/Clean.cr) · [Glossary](#glossary)

## Storage

### storage (-st)

Inspect devices and plan the installation layout.

`ism storage [command]`

```sh
ism storage show
```

Check the model and capacity. Device names can change after reboot.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Storage/Storage.cr) · [Glossary](#glossary)

### storage show (-s)

Inspect storage and the selected installation target.

`ism storage show [device]`

```sh
ism storage show /dev/sda
```

Check the model and capacity. Device names can change after reboot.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Storage/Show/Show.cr) · [Glossary](#glossary)

### storage plan (-p)

On a live system, mount an independent writable Ext4 or XFS partition at /mnt/recovery first. Run ism settings setrecoverypath /mnt/recovery. Use ism settings setrecoverypath Automatic to return to automatic selection. Confirm the path with ism settings show. The path is checked again at execution. An ordinary directory on the live root cannot substitute for a mounted recovery partition.

StorageRecovery defaults to Automatic. Required needs a provisioned TPM. Without provisioning, Automatic stops unless you explicitly authorise a reduced fallback with ism security host StorageRecovery setFallback Reduced. This keeps signed records, but restoring the whole host can hide a rollback. A TPM error or an invalid signature always stops recovery. Enable Required with ism security host StorageRecovery setState Required.

Press Ctrl+C once and wait for ISM to exit. For example, during partitioning ISM lets the current tool finish, checks the result where possible and stops before the next destructive step. Another Ctrl+C does not force a stop. If registration has started, ISM can finish it. Check the storage state before retrying. Cancellation cannot undo a disk write.

Review, replace, remove or save a storage proposal.

**Before applying a storage plan**

For storage inspection on the managing host, provide Libblkid 2.41 or newer in the 2.x series, libseccomp.so.2, setpriv, Bubblewrap and 14 exclusive subordinate IDs for ism in both /etc/subuid and /etc/subgid. Check for overlaps before extending a range. The volume probe uses offset 13. ISM compiles it locally on first use. Keep lsblk for device discovery.

Automatic mounts require private mount namespaces, the Linux descriptor-based mount API and unique statx mount IDs. Use a host with these features enabled and permission to create namespaces. ISM tests a private temporary mount and opens the requested filesystem contexts before writing a partition table. If these checks fail, correct the host setup and retry. ISM never retries through the mount command.

For example, if another mount covers /mnt/ism/boot during cleanup, ISM refuses to unmount it. Check the disk and its children with ism storage show, close processes using the target and inspect the mount tree before retrying. A failed cleanup may leave volumes active. A rollback of mounts cannot undo formatting.

`ism storage plan [device] [withMountPoint=path:filesystem:size] [options]`

```sh
ism storage plan /dev/sda withMountPoint=/:Ext4:100GiB
```

The device is an example. Saving the proposal leaves disk work pending until plan resolution.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Storage/Plan/Plan.cr) · [Glossary](#glossary)

## Environment

### environment (-e)

Inspect environment providers and manage administrator preferences.

`ism environment [command]`

```sh
ism environment search java
```

Search permitted variables before changing the build environment.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Environment/Environment.cr) · [Glossary](#glossary)

### environment show (-s)

Show system and build variables.

`ism environment show`

```sh
ism environment show
```

Search permitted variables before changing the build environment.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Environment/Show/Show.cr) · [Glossary](#glossary)

### environment search (-se)

Find variables and providers.

`ism environment search [query]`

```sh
ism environment search java
```

Search permitted variables before changing the build environment.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Environment/Search/Search.cr) · [Glossary](#glossary)

### environment set (-set)

Set a permitted value.

`ism environment set [variable] [value]`

```sh
ism environment set CFLAGS "-O2 -pipe"
```

Search permitted variables before changing the build environment.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Environment/Set/Set.cr) · [Glossary](#glossary)

### environment reset (-r)

Restore automatic selection.

`ism environment reset [variable]`

```sh
ism environment reset CFLAGS
```

Search permitted variables before changing the build environment.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Environment/Reset/Reset.cr) · [Glossary](#glossary)

## Components

### component (-c)

Inspect and configure the components of your system.

`ism component [name] [action]`

```sh
ism component show
```

Search for the component value first. Check the pending plan after changing it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/Component.cr) · [Glossary](#glossary)

### component show (-s)

Run ism component Linker show to inspect the preference. Automatic lets ISM select a driver for each applicable phase. Use ism component Linker setDefault Binutils to prefer GNU BFD.

View current selections.

`ism component [name] show`

```sh
ism component show
```

Search for the component value first. Check the pending plan after changing it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/Show/Show.cr) · [Glossary](#glossary)

### component setupall (-sa)

Fill unset components from available defaults.

`ism component setupall`

```sh
ism component setupall
```

Existing choices are preserved. A missing provider can leave a selection unset.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/SetupAll/SetupAll.cr) · [Glossary](#glossary)

### component search (-se)

Find languages or timezones

`ism component [name] search [query]`

```sh
ism component Language search english
```

Search for the component value first. Check the pending plan after changing it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/Search/Search.cr) · [Glossary](#glossary)

### component enable (-e)

Enable a choice, replacing a single selection if necessary.

`ism component [name] enable [value]`

```sh
ism component FileSystem enable Btrfs
```

Search for the component value first. Check the pending plan after changing it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/Enable/Enable.cr) · [Glossary](#glossary)

### component disable (-d)

Disable a choice.

`ism component [name] disable [value]`

```sh
ism component FileSystem disable Btrfs
```

Search for the component value first. Check the pending plan after changing it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/Disable/Disable.cr) · [Glossary](#glossary)

### component setDefault (-sd)

Automatic is the default for new Linker selections. Existing explicit choices remain in effect. Run ism component Linker setDefault Automatic to use package recommendations again. Review the change with ism plan show before running ism plan resolve.

For example, if a package recommends Wild and permits Mold, an explicit Mold selection wins. If a second rule permits only Bfd during staged installation and both lists allow it, ISM uses Bfd for that phase. Changing a recommendation alone leaves installed binaries in place.

Select the sole choice or enable a preferred choice.

`ism component [name] setDefault [value]`

```sh
ism component Language setDefault English/UK
```

A valid preference also enables the selected value.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Component/SetDefault/SetDefault.cr) · [Glossary](#glossary)

## Implementations

### implementation (-i)

Find the software that supplies a required feature.

`ism implementation [name] [action]`

```sh
ism implementation show
```

Check which provider satisfies a selected implementation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Implementation/Implementation.cr) · [Glossary](#glossary)

### implementation show (-s)

List implementations or inspect one.

`ism implementation [name] show`

```sh
ism implementation show
```

Check which provider satisfies a selected implementation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Implementation/Show/Show.cr) · [Glossary](#glossary)

## Kernel

### kernel (-k)

Manage the selected kernel configuration.

**Recover a kernel configuration**

Use ism kernel search CONFIG_IKCONFIG to check embedding. The supplied providers request CONFIG_IKCONFIG=y for fresh defaults. Use ism kernel disable CONFIG_IKCONFIG to opt out or ism kernel enable CONFIG_IKCONFIG to enable it. Choose the built-in mode when prompted. Existing configurations keep their choice. CONFIG_IKCONFIG_PROC controls access through /proc/config.gz separately.

ISM keeps `/boot/config-<release>` as the configuration used to build that release. For example, enabling Btrfs in the working .config prepares a future build. The change takes effect when you install and boot the rebuilt kernel. If the working file is missing, ISM can seed a new candidate from the authenticated installation. Pending edits still use the source tree.

Existing kernels without a signed ISM record require manual review. Keep their boot entries and install a trusted kernel under a distinct release before relying on recovery. ISM does not automatically trust an old installation.

`ism kernel [command]`

```sh
ism kernel search CONFIG_USB
```

Verify boot and storage requirements before removing kernel support.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Kernel/Kernel.cr) · [Glossary](#glossary)

### kernel enable (-e)

Enable a kernel option or set its value while preserving software requirements.

`ism kernel enable [kerneloption]`

```sh
ism kernel enable CONFIG_BTRFS_FS
```

Verify boot and storage requirements before removing kernel support.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Kernel/Enable/Enable.cr) · [Glossary](#glossary)

### kernel disable (-d)

Disable a Boolean or tristate kernel option if software requirements allow it.

`ism kernel disable [kerneloption]`

```sh
ism kernel disable CONFIG_BTRFS_FS
```

Verify boot and storage requirements before removing kernel support.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Kernel/Disable/Disable.cr) · [Glossary](#glossary)

### kernel search (-s)

Search kernel symbols and show their descriptions, supported states and current values.

`ism kernel search [kerneloption]`

```sh
ism kernel search CONFIG_USB
```

Verify boot and storage requirements before removing kernel support.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Kernel/Search/Search.cr) · [Glossary](#glossary)

## Ports

### port (-p)

Manage ISM ports.

`ism port [command]`

```sh
ism port search Web
```

Use a trusted repository. Synchronise it before searching for new releases.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Port/Port.cr) · [Glossary](#glossary)

### port open (-o)

Before opening an HTTPS port, obtain its .trust file through an independently trusted channel. Compare the URL, both public keys, renewal and validity in seconds, network scope and minimum master commit with the provider. Install it under /etc/ism/port-trust using the registered port name. For example, ProgrammingTools-Main.trust is required for ism port open https://github.com/Fulgurance/ProgrammingTools-Main. See Finding software in the architecture guide for library setup. Local Git sources use committed master. Plain local directories use their staged development recipes. Neither local mode establishes provider authenticity.

In help examples the URL is a single command argument. In settings, the same address is displayed as a URL.

Register a remote port by URL or a local port by directory.

`ism port open [url or path]`

```sh
ism port open https://github.com/Fulgurance/WebBrowsers-Main
```

Use a trusted repository. Synchronise it before searching for new releases.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Port/Open/Open.cr) · [Glossary](#glossary)

### port close (-c)

Closing a port removes its local snapshot and registration. Preserve any separate development work and keep the independently verified trust file for future registration.

Close a registered port by name.

`ism port close [portname]`

```sh
ism port close WebBrowsers-Main
```

Use a trusted repository. Synchronise it before searching for new releases.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Port/Close/Close.cr) · [Glossary](#glossary)

### port synchronize (-sy)

Run ism port synchronize to refresh open ports. A failed port keeps its last published snapshot. Successful ports can advance independently. ISM reports failed ports and returns a failure status. Check dependency resolution again before installing. An expired checkpoint blocks a new refresh. Existing verified files remain accessible. Ask the provider to renew, check the clock and retry. An unsigned existing remote checkout requires a fresh registration. Preserve local edits outside ISM before closing a port.

When only software preferences change within one command, ISM can verify and read the same signed generation again. For example, changing an option can require a second dependency calculation. ISM applies the new option to the original inputs. A missing or different generation requires a fresh scan. An invalid signature stops the operation.

Catalogue format 4 includes a signed listing and the original declarations for records that require the full parser. This costs disk space but avoids reopening thousands of files during a settings refresh. A new command checks editable ports again because the signature alone cannot establish that those directories are unchanged. A writable load rebuilds an older authenticated format automatically. Resolve outstanding plans again after upgrading.

Synchronise Archivers-Main and Implementations-Main together. Zstd provides CatalogueCompression. For example, edit a local recipe in its original development folder, run ism port synchronize and resolve a new plan. ISM uses the staged copy. A local catalogue signature protects stored contents and does not establish trust in the original author.

Each fresh command that loads the catalogue checks the port files. The generation covers the directory inventory, version history, software records, installers, public keys, security maps, configuration descriptors, advisories, compilation policies, language choices and time zones. The installation task compares its generation with the approved plan. For example, a changed Bash policy requires a new plan. Cached provider names narrow the search. ISM still applies version, option, architecture and administrator constraints when selecting providers.

Refresh the software catalogue from remote ports and local directories.

`ism port synchronize`

```sh
ism port synchronize
```

Refreshes open repositories. Check pending defaults again if new providers became available.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Port/Synchronize/Synchronize.cr) · [Glossary](#glossary)

### port search (-s)

Run ism port search ProgrammingTools to inspect the publication signature, freshness protection, renewal interval and expiry. For example, a six-hour renewal can be overdue while its one-day checkpoint is still valid. Freshness describes the validity window, not the strength of the signature. Very high covers up to 1 day, high up to 7, moderate up to 30, limited up to 90 and low beyond 90. Unlimited has no expiry protection. A valid old release can be replayed on a fresh system.

Search registered ports by full or partial name.

`ism port search [portname]`

```sh
ism port search Web
```

Use a trusted repository. Synchronise it before searching for new releases.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Port/Search/Search.cr) · [Glossary](#glossary)

## Security controls

### security (-sc)

Manage system security.

`ism security [command]`

```sh
ism security show
```

Use host for the running machine and target for the system you are preparing.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Security.cr) · [Glossary](#glossary)

### security show (-s)

Run ism security show ConfidentialMemory to inspect the mandatory layer. The host needs libsodium.so.26 for the default allocator, plus libseccomp.so.2 and Linux terminal support for interactive input. A missing guard or unsafe terminal stops input. The installation target and the running host have separate settings.

Display policy values or explain one protection.

`ism security show [protection]`

```sh
ism security show dependencyintegrity
```

Omit the name to list protections. This view leaves settings unchanged.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Show/Show.cr) · [Glossary](#glossary)

### security history (-h)

Show protections recorded at installation.

`ism security history <software> [...]`

```sh
ism security history Bash
```

Read the recorded build conditions. Current preferences may have changed since installation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/History/History.cr) · [Glossary](#glossary)

## Host protections

### security host (-ho)

Inspect and configure host protections.

`ism security host [protection] [action]`

```sh
ism security host dependencyintegrity
```

Host changes apply immediately. Use ism security show dependencypreverification to review full scans.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/Host.cr) · [Glossary](#glossary)

### security host setstate (-s)

StorageRecovery defaults to Automatic. Required needs a provisioned TPM. Without provisioning, Automatic stops unless you explicitly authorise a reduced fallback with ism security host StorageRecovery setFallback Reduced. This keeps signed records, but restoring the whole host can hide a rollback. A TPM error or an invalid signature always stops recovery. Enable Required with ism security host StorageRecovery setState Required.

Only for a disposable installation where losing recovery is acceptable, use ism security host StorageRecovery setState Disabled. Confirm each destructive plan separately. The journal stays under /run/ism-storage. A signed reference on the host prevents blind retries if session data disappears. Set the state back to Automatic before the next installation.

ProcessIsolation uses the existing security settings. Required needs a trusted, writable cgroup v2 hierarchy with cgroup.kill for supervised operations. Automatic can use child supervision alone when group support is unavailable and the fallback permits Reduced. ISM reports the reduction. Disabled keeps child adoption, targeted signalling and storage cancellation active.

Set Required, Automatic or Disabled.

`ism security host <protection> setState <value>`

```sh
ism security host compilationmeasurement setState required
```

Required stops if unavailable. Automatic follows fallback rules. Disabled skips an optional protection.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/SetState/SetState.cr) · [Glossary](#glossary)

### security host setfallback (-sf)

Locking is required by default. A global Reduced policy does not authorise unlocked memory. Only ism security host ConfidentialMemory setFallback Reduced allows this exception. Unlocked pages may reach swap. Interactive secrets require confirmation and signing operations report reduced protection. Restore the stricter policy with ism security host ConfidentialMemory setFallback Equivalent. Protection or integrity errors stop the operation.

StorageRecovery defaults to Automatic. Required needs a provisioned TPM. Without provisioning, Automatic stops unless you explicitly authorise a reduced fallback with ism security host StorageRecovery setFallback Reduced. This keeps signed records, but restoring the whole host can hide a rollback. A TPM error or an invalid signature always stops recovery. Enable Required with ism security host StorageRecovery setState Required.

Compare Current and Requested. For example, Inherit removes an individual exception so the protection follows the default fallback.

Set the default or an individual fallback. Use Inherit to clear an exception.

`ism security host [protection] setFallback <value>`

```sh
ism security host compilationmeasurement setFallback equivalent
```

Omit the protection to set the scope default. Choose equivalent, reduced or disabled. Inherit clears one exception.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/SetFallback/SetFallback.cr) · [Glossary](#glossary)

### security host resetfallback (-rf)

Reset the default and clear all fallback exceptions.

`ism security host resetFallback`

```sh
ism security host resetFallback
```

Restores Equivalent and clears all fallback exceptions in this scope, including an incompatible reduced preference.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/ResetFallback/ResetFallback.cr) · [Glossary](#glossary)

### security host setimplementation (-si)

Automatic starts with Libsodium. For example, ism security host ConfidentialMemory setImplementation ProtectedMemory selects the experimental Linux allocator. Use ism security host ConfidentialMemory setImplementation Automatic to restore the default. ProtectedMemory uses guard pages and a checked boundary marker. It has less independent validation. Portable recovery cryptography still needs Libsodium.

Select an implementation or restore Automatic.

`ism security host <protection> setImplementation <value>`

```sh
ism security host workspaceintegrity setImplementation automatic
```

WorkspaceIntegrity tries BtrfsSnapshot, Reflink and PrivateCopy. All verify the copied tree. PrivateCopy needs more space.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/SetImplementation/SetImplementation.cr) · [Glossary](#glossary)

### security host addalternative (-a)

For example, ism security host ConfidentialMemory addAlternative ProtectedMemory allows the native allocator if the preferred library cannot be loaded and fallback is permitted. This does not authorise unlocked memory. Removing this alternative prevents that automatic switch.

Prepare an additional implementation.

`ism security host <protection> addAlternative <value>`

```sh
ism security host elfinspection addAlternative readelf
```

ElfInspection stays Required. Libelf is preferred. Readelf needs a private tools tree and adds time and memory for a second check.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/AddAlternative/AddAlternative.cr) · [Glossary](#glossary)

### security host removealternative (-r)

Remove a standby implementation.

`ism security host <protection> removeAlternative <value>`

```sh
ism security host compilationmeasurement removeAlternative strace
```

Keep the installed tool. Removing an ELF standby also revokes permission to switch to it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/RemoveAlternative/RemoveAlternative.cr) · [Glossary](#glossary)

### security host setattachment (-sa)

Allow only this attachment or restore Automatic.

`ism security host dependencyintegrity setAttachment <value>`

```sh
ism security host dependencyintegrity setAttachment filebacked
```

Choose filebacked or loopdevice to allow only that attachment. Automatic restores both. Enable dependency integrity separately.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/SetAttachment/SetAttachment.cr) · [Glossary](#glossary)

### security host addattachment (-aa)

Allow another attachment after the preferred one.

`ism security host dependencyintegrity addAttachment <value>`

```sh
ism security host dependencyintegrity addAttachment loopdevice
```

After choosing FileBacked, allow LoopDevice second. DmVerity still takes priority if preferred and permitted.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/AddAttachment/AddAttachment.cr) · [Glossary](#glossary)

### security host removeattachment (-ra)

Prohibit an attachment while retaining another.

`ism security host dependencyintegrity removeAttachment <value>`

```sh
ism security host dependencyintegrity removeAttachment loopdevice
```

Remove loop devices to require direct image mounts. Keep one attachment. Review the target plan before applying changes.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/RemoveAttachment/RemoveAttachment.cr) · [Glossary](#glossary)

### security host setformat (-sfo)

Allow only EROFS or SquashFS. Automatic restores both in that order.

`ism security host dependencyintegrity setFormat <value>`

```sh
ism security host dependencyintegrity setFormat squashfs
```

Choose erofs or squashfs to permit just one format. Automatic restores EROFS first and SquashFS second. This leaves integrity enforcement unchanged.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/SetFormat/SetFormat.cr) · [Glossary](#glossary)

### security host addformat (-af)

Allow an additional dependency image format.

`ism security host dependencyintegrity addFormat <value>`

```sh
ism security host dependencyintegrity addFormat erofs
```

After setFormat squashfs, add EROFS so access rules can be preserved. Both formats need matching builders and kernel support.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/AddFormat/AddFormat.cr) · [Glossary](#glossary)

### security host removeformat (-rfo)

Exclude an image format. Keep at least one.

`ism security host dependencyintegrity removeFormat <value>`

```sh
ism security host dependencyintegrity removeFormat squashfs
```

Keep at least one format. SquashFS needs a loop device. A target change waits for plan resolution.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/RemoveFormat/RemoveFormat.cr) · [Glossary](#glossary)

### security host reset (-re)

Restore minimal settings for this scope or protection.

`ism security host [protection] reset`

```sh
ism security host compilationmeasurement reset
```

Omit the protection to restore all minimal security settings for this scope. Use resetFallback for fallback rules alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Host/Reset/Reset.cr) · [Glossary](#glossary)

## Target protections

### security target (-t)

Inspect and configure target protections.

`ism security target [protection] [action]`

```sh
ism security target dependencyintegrity
```

Review requested values with ism plan show. Support is checked on the target.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/Target.cr) · [Glossary](#glossary)

### security target setstate (-s)

Required StorageRecovery requests CONFIG_TCG_TPM through Implementations-Main. Verify the running host separately.

The target kernel plan requests CONFIG_CGROUPS through ProcessContainment when ProcessIsolation is enabled. The running host must also provide the required hierarchy. A target setting cannot grant host permissions.

Set Required, Automatic or Disabled.

`ism security target <protection> setState <value>`

```sh
ism security target compilationmeasurement setState required
```

Required stops if unavailable. Automatic follows fallback rules. Disabled skips an optional protection.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/SetState/SetState.cr) · [Glossary](#glossary)

### security target setfallback (-sf)

Set the default or an individual fallback. Use Inherit to clear an exception.

`ism security target [protection] setFallback <value>`

```sh
ism security target compilationmeasurement setFallback inherit
```

Omit the protection to set the scope default. Choose equivalent, reduced or disabled. Inherit clears one exception.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/SetFallback/SetFallback.cr) · [Glossary](#glossary)

### security target resetfallback (-rf)

Reset the default and clear all fallback exceptions.

`ism security target resetFallback`

```sh
ism security target resetFallback
```

Restores Equivalent and clears all fallback exceptions in this scope, including an incompatible reduced preference.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/ResetFallback/ResetFallback.cr) · [Glossary](#glossary)

### security target setimplementation (-si)

For example, ism security target ConfidentialMemory setImplementation Libsodium selects the guarded allocator for the target. Synchronise Implementations-Main and SecurityLibraries-Main first.

Check the protection name above the table. Changing Strace to Automatic asks ISM to choose the implementation again. The host policy still governs the current installation.

Select an implementation or restore Automatic.

`ism security target <protection> setImplementation <value>`

```sh
ism security target workspaceintegrity setImplementation automatic
```

WorkspaceIntegrity tries BtrfsSnapshot, Reflink and PrivateCopy. All verify the copied tree. PrivateCopy needs more space.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/SetImplementation/SetImplementation.cr) · [Glossary](#glossary)

### security target addalternative (-a)

Prepare an additional implementation.

`ism security target <protection> addAlternative <value>`

```sh
ism security target compilationmeasurement addAlternative strace
```

Enable measurement first. Check the target plan for the extra tool before resolving.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/AddAlternative/AddAlternative.cr) · [Glossary](#glossary)

### security target removealternative (-r)

Remove a standby implementation.

`ism security target <protection> removeAlternative <value>`

```sh
ism security target compilationmeasurement removeAlternative strace
```

Keep the installed tool. Removing an ELF standby also revokes permission to switch to it.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/RemoveAlternative/RemoveAlternative.cr) · [Glossary](#glossary)

### security target setattachment (-sa)

Allow only this attachment or restore Automatic.

`ism security target dependencyintegrity setAttachment <value>`

```sh
ism security target dependencyintegrity setAttachment filebacked
```

Choose filebacked or loopdevice to allow only that attachment. Automatic restores both. Enable dependency integrity separately.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/SetAttachment/SetAttachment.cr) · [Glossary](#glossary)

### security target addattachment (-aa)

Allow another attachment after the preferred one.

`ism security target dependencyintegrity addAttachment <value>`

```sh
ism security target dependencyintegrity addAttachment loopdevice
```

After choosing FileBacked, allow LoopDevice second. DmVerity still takes priority if preferred and permitted.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/AddAttachment/AddAttachment.cr) · [Glossary](#glossary)

### security target removeattachment (-ra)

Prohibit an attachment while retaining another.

`ism security target dependencyintegrity removeAttachment <value>`

```sh
ism security target dependencyintegrity removeAttachment loopdevice
```

Remove loop devices to require direct image mounts. Keep one attachment. Review the target plan before applying changes.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/RemoveAttachment/RemoveAttachment.cr) · [Glossary](#glossary)

### security target setformat (-sfo)

Allow only EROFS or SquashFS. Automatic restores both in that order.

`ism security target dependencyintegrity setFormat <value>`

```sh
ism security target dependencyintegrity setFormat squashfs
```

Choose erofs or squashfs to permit just one format. Automatic restores EROFS first and SquashFS second. This leaves integrity enforcement unchanged.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/SetFormat/SetFormat.cr) · [Glossary](#glossary)

### security target addformat (-af)

Allow an additional dependency image format.

`ism security target dependencyintegrity addFormat <value>`

```sh
ism security target dependencyintegrity addFormat erofs
```

After setFormat squashfs, add EROFS so access rules can be preserved. Both formats need matching builders and kernel support.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/AddFormat/AddFormat.cr) · [Glossary](#glossary)

### security target removeformat (-rfo)

Exclude an image format. Keep at least one.

`ism security target dependencyintegrity removeFormat <value>`

```sh
ism security target dependencyintegrity removeFormat squashfs
```

Keep at least one format. SquashFS needs a loop device. A target change waits for plan resolution.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/RemoveFormat/RemoveFormat.cr) · [Glossary](#glossary)

### security target reset (-re)

Restore minimal settings for this scope or protection.

`ism security target [protection] reset`

```sh
ism security target compilationmeasurement reset
```

Omit the protection to restore all minimal security settings for this scope. Use resetFallback for fallback rules alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Target/Reset/Reset.cr) · [Glossary](#glossary)

## Profiles

### security profile (-p)

Manage independent security snapshots.

`ism security profile [command]`

```sh
ism security profile list
```

Applying a profile copies its choices. Later edits leave earlier copies alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Profile/Profile.cr) · [Glossary](#glossary)

### security profile list (-l)

List saved profiles.

`ism security profile list`

```sh
ism security profile list
```

Applying a profile copies its choices. Later edits leave earlier copies alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Profile/List/List.cr) · [Glossary](#glossary)

### security profile show (-s)

Inspect a saved profile.

`ism security profile show <name>`

```sh
ism security profile show Workstation
```

Applying a profile copies its choices. Later edits leave earlier copies alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Profile/Show/Show.cr) · [Glossary](#glossary)

### security profile save (-sa)

Save a policy snapshot.

`ism security profile save <name> <host|target>`

```sh
ism security profile save Workstation host
```

Applying a profile copies its choices. Later edits leave earlier copies alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Profile/Save/Save.cr) · [Glossary](#glossary)

### security profile apply (-a)

Copy a saved policy into a configuration.

`ism security profile apply <name> <host|target>`

```sh
ism security profile apply Workstation target
```

Applying a profile copies its choices. Later edits leave earlier copies alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Profile/Apply/Apply.cr) · [Glossary](#glossary)

### security profile delete (-d)

Delete a snapshot without changing active settings.

`ism security profile delete <name>`

```sh
ism security profile delete Workstation
```

Applying a profile copies its choices. Later edits leave earlier copies alone.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Profile/Delete/Delete.cr) · [Glossary](#glossary)

## Audit and verification

### security audit (-a)

Check installed software against the available security advisories.

`ism security audit`

```sh
ism security audit
```

Check both advisories and installed files. They answer different questions.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Audit/Audit.cr) · [Glossary](#glossary)

### security verify (-v)

Verify installed files against authenticated installation records.

`ism security verify [software ...]`

```sh
ism security verify
```

Check both advisories and installed files. They answer different questions.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Verify/Verify.cr) · [Glossary](#glossary)

## Keyring and locking

### security keyring (-k)

Manage accepted software public keys.

`ism security keyring [command]`

```sh
ism security keyring list
```

Check key identities and keep an independent recovery method before changing trust.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Keyring/Keyring.cr) · [Glossary](#glossary)

### security keyring list (-l)

List accepted public keys and their numbers.

`ism security keyring list`

```sh
ism security keyring list
```

Check key identities and keep an independent recovery method before changing trust.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Keyring/List/List.cr) · [Glossary](#glossary)

### security keyring add (-a)

Import a public key from a local INF file or a URL.

`ism security keyring add [path or url]`

```sh
ism security keyring add ./PublicKey.inf
```

Check key identities and keep an independent recovery method before changing trust.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Keyring/Add/Add.cr) · [Glossary](#glossary)

### security keyring delete (-d)

Delete a key by its number. Run ism security keyring list first.

`ism security keyring delete [number]`

```sh
ism security keyring delete 2
```

The number is an example. List keys again before deleting a key.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Keyring/Delete/Delete.cr) · [Glossary](#glossary)

### security locksystem (-l)

Lock access to protected library and executable directories.

`ism security locksystem`

```sh
ism security locksystem
```

Check key identities and keep an independent recovery method before changing trust.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/LockSystem/LockSystem.cr) · [Glossary](#glossary)

### security unlocksystem (-u)

Unlock access to protected library and executable directories.

`ism security unlocksystem`

```sh
ism security unlocksystem
```

Check key identities and keep an independent recovery method before changing trust.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/UnlockSystem/UnlockSystem.cr) · [Glossary](#glossary)

## Settings

### settings (-se)

Configure ISM settings.

`ism settings [command]`

```sh
ism settings show
```

Confirm the target path before applying any changes.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Settings.cr) · [Glossary](#glossary)

### settings show (-s)

In the GENERAL section of /var/ism/settings/Settings.inf on the managing host, downloadInactivityTimeout accepts Automatic or a positive whole number followed by s, m or h, up to 24h. Automatic allows 120 seconds without incoming data. For example, use 5m for a connection with long interruptions. A separate 30-second connection timeout still applies. There is no time limit for the whole archive.

Set minimumDownloadSpeed to Automatic, Disabled or a positive whole rate such as 4KiB/s. Units are B/s, KiB/s and MiB/s. Only an explicit rate can interrupt a progressing transfer for low speed. ISM checks it over active intervals of at least 30 seconds. An interrupted file can resume on a later run. Disabled keeps inactivity detection.

Recovery path is a host setting. Automatic selects storage during plan resolution.

Read the host paths first. Each shared setting appears once with Host and Target values side by side. When the target is the host, there is only one value column. For example, the target can use four build jobs while the host uses automatic selection.

Display current settings for the host and target.

`ism settings show`

```sh
ism settings show
```

Confirm the target path before applying any changes.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Show/Show.cr) · [Glossary](#glossary)

### settings settargetpath (-st)

Set the target path for installation.

`ism settings settargetpath [path]`

```sh
ism settings settargetpath /mnt/ism
```

Choose a dedicated destination. Never assume that an empty directory is a mounted disk.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/SetTargetPath/SetTargetPath.cr) · [Glossary](#glossary)

### settings setrecoverypath (-sr)

On a live system, mount an independent writable Ext4 or XFS partition at /mnt/recovery first. Run ism settings setrecoverypath /mnt/recovery. Use ism settings setrecoverypath Automatic to return to automatic selection. Confirm the path with ism settings show. The path is checked again at execution. An ordinary directory on the live root cannot substitute for a mounted recovery partition.

Automatic prefers the dedicated mount /run/ism/recovery and otherwise checks /var/lib/ism-storage. The location must use a writable direct block-backed Ext4 or XFS filesystem independent of the destination. Keep its directory and ancestors root-owned with no group or other write access. ISM checks mount identity and reserves a free-space margin of 16 MiB at checks. That margin does not guarantee space for the whole installation. Device-mapper, network and temporary recovery filesystems are excluded. A missing recovery drive stops publication.

Choose Automatic or an existing absolute directory for storage recovery.

`ism settings setrecoverypath [path]`

```sh
ism settings setrecoverypath /mnt/recovery
```

Mount the recovery drive first.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/SetRecoveryPath/SetRecoveryPath.cr) · [Glossary](#glossary)

## Host settings

### settings host (-h)

Configure the host.

`ism settings host [command]`

```sh
ism settings host setname MyLinux
```

This affects the machine running ISM. Inspect the current setting first.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/Host.cr) · [Glossary](#glossary)

### settings host setsecurityseverity (-ss)

Set the host security severity to low, medium, high or critical.

`ism settings host setsecurityseverity [severity]`

```sh
ism settings host setsecurityseverity high
```

Host setting. Choose the lowest advisory severity you want to act on.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetSecuritySeverity/SetSecuritySeverity.cr) · [Glossary](#glossary)

### settings host setsecuritypolicy (-sp)

Set the host security policy to permissive, interactive or strict.

`ism settings host setsecuritypolicy [policy]`

```sh
ism settings host setsecuritypolicy strict
```

Host setting. Check how ISM should respond to an advisory.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetSecurityPolicy/SetSecurityPolicy.cr) · [Glossary](#glossary)

### settings host setdefaultmirror (-sdm)

Set the mirror name for the host.

`ism settings host setdefaultmirror [mirror]`

```sh
ism settings host setdefaultmirror Uk
```

Host setting. Use a configured mirror name.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetDefaultMirror/SetDefaultMirror.cr) · [Glossary](#glossary)

### settings host enablebuildkerneloptionsasmodule (-ebkoam)

Enable the preference for loadable modules for the host. Explicit requirements take priority.

`ism settings host enablebuildkerneloptionsasmodule`

```sh
ism settings host enablebuildkerneloptionsasmodule
```

Host setting. Check boot-critical drivers before selecting modules.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/EnableBuildKernelOptionsAsModule/EnableBuildKernelOptionsAsModule.cr) · [Glossary](#glossary)

### settings host disablebuildkerneloptionsasmodule (-dbkoam)

Disable the preference for loadable modules for the host. Explicit requirements take priority.

`ism settings host disablebuildkerneloptionsasmodule`

```sh
ism settings host disablebuildkerneloptionsasmodule
```

Host setting. Check boot-critical drivers before changing module preferences.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/DisableBuildKernelOptionsAsModule/DisableBuildKernelOptionsAsModule.cr) · [Glossary](#glossary)

### settings host enableautobuildkernel (-eabk)

Enable automatic kernel rebuilds when software requirements change for the host.

`ism settings host enableautobuildkernel`

```sh
ism settings host enableautobuildkernel
```

Host setting. Review pending kernel changes first.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/EnableAutoBuildKernel/EnableAutoBuildKernel.cr) · [Glossary](#glossary)

### settings host disableautobuildkernel (-dabk)

Disable automatic kernel rebuilds when software requirements change for the host.

`ism settings host disableautobuildkernel`

```sh
ism settings host disableautobuildkernel
```

Host setting. Plan how to build future kernel changes manually.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/DisableAutoBuildKernel/DisableAutoBuildKernel.cr) · [Glossary](#glossary)

### settings host enableautodeployservices (-eads)

Enable automatic service deployment for the host.

`ism settings host enableautodeployservices`

```sh
ism settings host enableautodeployservices
```

Host setting. Check which services the software provides.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/EnableAutoDeployServices/EnableAutoDeployServices.cr) · [Glossary](#glossary)

### settings host disableautodeployservices (-dads)

Disable automatic service deployment for the host.

`ism settings host disableautodeployservices`

```sh
ism settings host disableautodeployservices
```

Host setting. Check whether services will need manual setup.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/DisableAutoDeployServices/DisableAutoDeployServices.cr) · [Glossary](#glossary)

### settings host setbuildjobs (-sbj)

Set host build jobs to automatic or a positive integer.

`ism settings host setbuildjobs automatic|N`

```sh
ism settings host setbuildjobs automatic
```

Recalculate at each phase or request a number. Port and CPU limits still apply.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetBuildJobs/SetBuildJobs.cr) · [Glossary](#glossary)

### settings host setmemoryperjob (-sm)

Set the memory estimate per job. Use MiB, GiB or default.

`ism settings host setmemoryperjob SIZE|default`

```sh
ism settings host setmemoryperjob 1536MiB
```

Start at 1 GiB per job. A larger port estimate takes precedence. Use default to reset.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetMemoryPerJob/SetMemoryPerJob.cr) · [Glossary](#glossary)

### settings host setparallelism (-spa)

Choose automatic, physical or logical CPU scheduling.

`ism settings host setparallelism automatic|physical|logical`

```sh
ism settings host setparallelism physical
```

Physical counts cores. Logical includes sibling threads. Automatic allows extra memory for siblings.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetParallelism/SetParallelism.cr) · [Glossary](#glossary)

### settings host setbuildoptions (-sbo)

Set the compiler flags for the host.

`ism settings host setbuildoptions [flags]`

```sh
ism settings host setbuildoptions "-O2 -march=native -pipe"
```

Host setting. Avoid -march=native if the destination CPU differs.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetBuildOptions/SetBuildOptions.cr) · [Glossary](#glossary)

### settings host setarchitecture (-sar)

Set the architecture for the host.

`ism settings host setarchitecture [architecture]`

```sh
ism settings host setarchitecture x86_64
```

Host setting. Match the processor that will run the result.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetArchitecture/SetArchitecture.cr) · [Glossary](#glossary)

### settings host setvendor (-sve)

Set the vendor for the host.

`ism settings host setvendor [vendor]`

```sh
ism settings host setvendor pc
```

Host setting. This identifies the vendor in the build triplet.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetVendor/SetVendor.cr) · [Glossary](#glossary)

### settings host setoperatingsystem (-so)

Set the operating system for the host.

`ism settings host setoperatingsystem [operatingsystem]`

```sh
ism settings host setoperatingsystem linux
```

Host setting. Use the operating system name expected by the toolchain.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetOperatingSystem/SetOperatingSystem.cr) · [Glossary](#glossary)

### settings host setabi (-sa)

Set the ABI for the host.

`ism settings host setabi [abi]`

```sh
ism settings host setabi gnu
```

Host setting. The ABI determines how compiled code works with system libraries.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetAbi/SetAbi.cr) · [Glossary](#glossary)

### settings host setname (-sn)

Set the name for the host.

`ism settings host setname [name]`

```sh
ism settings host setname MyLinux
```

Host setting. Use a short distribution name.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetName/SetName.cr) · [Glossary](#glossary)

### settings host setfullname (-sfn)

Set the full name for the host.

`ism settings host setfullname [fullname]`

```sh
ism settings host setfullname "My Linux Distribution"
```

Host setting. Quote a display name that includes spaces.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetFullName/SetFullName.cr) · [Glossary](#glossary)

### settings host setid (-si)

Set the ID for the host.

`ism settings host setid [id]`

```sh
ism settings host setid mylinux
```

Host setting. Choose a stable identifier for scripts.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetId/SetId.cr) · [Glossary](#glossary)

### settings host setrelease (-sr)

Set the release for the host.

`ism settings host setrelease [release]`

```sh
ism settings host setrelease 1
```

Host setting. Use the distribution release label.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetRelease/SetRelease.cr) · [Glossary](#glossary)

### settings host setcodename (-scn)

Set the code name for the host.

`ism settings host setcodename [codename]`

```sh
ism settings host setcodename Aurora
```

Host setting. Give this release a memorable name.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetCodeName/SetCodeName.cr) · [Glossary](#glossary)

### settings host setdescription (-sd)

Set the description for the host.

`ism settings host setdescription [description]`

```sh
ism settings host setdescription "My Linux Distribution"
```

Host setting. Quote a description containing spaces.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetDescription/SetDescription.cr) · [Glossary](#glossary)

### settings host setversion (-sv)

Set the version for the host.

`ism settings host setversion [version]`

```sh
ism settings host setversion 1.0
```

Host setting. Use the version displayed to people.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetVersion/SetVersion.cr) · [Glossary](#glossary)

### settings host setversionid (-svi)

Set the version ID for the host.

`ism settings host setversionid [versionid]`

```sh
ism settings host setversionid 1.0
```

Host setting. Keep this version identifier predictable for scripts.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetVersionId/SetVersionId.cr) · [Glossary](#glossary)

### settings host setansicolor (-sac)

Set the ANSI colour for the host.

`ism settings host setansicolor [ansicolor]`

```sh
ism settings host setansicolor "1;32"
```

Host setting. Quote the terminal colour sequence as one value.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetAnsiColor/SetAnsiColor.cr) · [Glossary](#glossary)

### settings host setcpename (-scpe)

Set the CPE name for the host.

`ism settings host setcpename [cpename]`

```sh
ism settings host setcpename cpe:/o:example:mylinux:1.0
```

Host setting. Use the platform identifier assigned to your distribution.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetCpeName/SetCpeName.cr) · [Glossary](#glossary)

### settings host sethomeurl (-shu)

Set the home URL for the host.

`ism settings host sethomeurl [homeurl]`

```sh
ism settings host sethomeurl https://example.org
```

Host setting. Replace example.org with your project site.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetHomeUrl/SetHomeUrl.cr) · [Glossary](#glossary)

### settings host setsupporturl (-ssu)

Set the support URL for the host.

`ism settings host setsupporturl [supporturl]`

```sh
ism settings host setsupporturl https://example.org/support
```

Host setting. Direct users to the support page.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetSupportUrl/SetSupportUrl.cr) · [Glossary](#glossary)

### settings host setbugreporturl (-sbru)

Set the bug report URL for the host.

`ism settings host setbugreporturl [bugreporturl]`

```sh
ism settings host setbugreporturl https://example.org/issues
```

Host setting. Use a page where users can report problems.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetBugReportUrl/SetBugReportUrl.cr) · [Glossary](#glossary)

### settings host setprivacypolicyurl (-sppu)

Set the privacy policy URL for the host.

`ism settings host setprivacypolicyurl [privacypolicyurl]`

```sh
ism settings host setprivacypolicyurl https://example.org/privacy
```

Host setting. Link the applicable privacy notice.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetPrivacyPolicyUrl/SetPrivacyPolicyUrl.cr) · [Glossary](#glossary)

### settings host setbuildid (-sbi)

Set the build ID for the host.

`ism settings host setbuildid [buildid]`

```sh
ism settings host setbuildid 20261215
```

Host setting. Identify the particular build within a release.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetBuildId/SetBuildId.cr) · [Glossary](#glossary)

### settings host setvariant (-sva)

Set the variant for the host.

`ism settings host setvariant [variant]`

```sh
ism settings host setvariant Desktop
```

Host setting. Use the edition name readers will see.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetVariant/SetVariant.cr) · [Glossary](#glossary)

### settings host setvariantid (-svai)

Set the variant ID for the host.

`ism settings host setvariantid [variantid]`

```sh
ism settings host setvariantid desktop
```

Host setting. Keep the edition identifier stable for tools.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Host/SetVariantId/SetVariantId.cr) · [Glossary](#glossary)

## Target settings

### settings target (-t)

Configure the target.

`ism settings target [command]`

```sh
ism settings target setname "My Linux"
```

This change is pending for the destination. Review it with ism plan show.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/Target.cr) · [Glossary](#glossary)

### settings target setsecurityseverity (-ss)

Set the target security severity to low, medium, high or critical.

`ism settings target setsecurityseverity [severity]`

```sh
ism settings target setsecurityseverity high
```

Pending target setting. Choose the lowest advisory severity you want to act on.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetSecuritySeverity/SetSecuritySeverity.cr) · [Glossary](#glossary)

### settings target setsecuritypolicy (-sp)

Set the target security policy to permissive, interactive or strict.

`ism settings target setsecuritypolicy [policy]`

```sh
ism settings target setsecuritypolicy strict
```

Pending target setting. Check how ISM should respond to an advisory.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetSecurityPolicy/SetSecurityPolicy.cr) · [Glossary](#glossary)

### settings target setdefaultmirror (-sdm)

Set the mirror name for the target.

`ism settings target setdefaultmirror [mirror]`

```sh
ism settings target setdefaultmirror Uk
```

Pending target setting. Use a configured mirror name.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetDefaultMirror/SetDefaultMirror.cr) · [Glossary](#glossary)

### settings target enablebuildkerneloptionsasmodule (-ebkoam)

Enable the preference for loadable modules for the target. Explicit requirements take priority.

`ism settings target enablebuildkerneloptionsasmodule`

```sh
ism settings target enablebuildkerneloptionsasmodule
```

Pending target setting. Check boot-critical drivers before selecting modules.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/EnableBuildKernelOptionsAsModule/EnableBuildKernelOptionsAsModule.cr) · [Glossary](#glossary)

### settings target disablebuildkerneloptionsasmodule (-dbkoam)

Disable the preference for loadable modules for the target. Explicit requirements take priority.

`ism settings target disablebuildkerneloptionsasmodule`

```sh
ism settings target disablebuildkerneloptionsasmodule
```

Pending target setting. Check boot-critical drivers before changing module preferences.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/DisableBuildKernelOptionsAsModule/DisableBuildKernelOptionsAsModule.cr) · [Glossary](#glossary)

### settings target enableautobuildkernel (-eabk)

Enable automatic kernel rebuilds when software requirements change for the target.

`ism settings target enableautobuildkernel`

```sh
ism settings target enableautobuildkernel
```

Pending target setting. Review pending kernel changes first.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/EnableAutoBuildKernel/EnableAutoBuildKernel.cr) · [Glossary](#glossary)

### settings target disableautobuildkernel (-dabk)

Disable automatic kernel rebuilds when software requirements change for the target.

`ism settings target disableautobuildkernel`

```sh
ism settings target disableautobuildkernel
```

Pending target setting. Plan how to build future kernel changes manually.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/DisableAutoBuildKernel/DisableAutoBuildKernel.cr) · [Glossary](#glossary)

### settings target enableautodeployservices (-eads)

Enable automatic service deployment for the target.

`ism settings target enableautodeployservices`

```sh
ism settings target enableautodeployservices
```

Pending target setting. Check which services the software provides.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/EnableAutoDeployServices/EnableAutoDeployServices.cr) · [Glossary](#glossary)

### settings target disableautodeployservices (-dads)

Disable automatic service deployment for the target.

`ism settings target disableautodeployservices`

```sh
ism settings target disableautodeployservices
```

Pending target setting. Check whether services will need manual setup.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/DisableAutoDeployServices/DisableAutoDeployServices.cr) · [Glossary](#glossary)

### settings target setbuildjobs (-sbj)

Set target build jobs to automatic or a positive integer.

`ism settings target setbuildjobs automatic|N`

```sh
ism settings target setbuildjobs automatic
```

Recalculate at each phase or request a number. Port and CPU limits still apply.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetBuildJobs/SetBuildJobs.cr) · [Glossary](#glossary)

### settings target setmemoryperjob (-sm)

Set the memory estimate per job. Use MiB, GiB or default.

`ism settings target setmemoryperjob SIZE|default`

```sh
ism settings target setmemoryperjob 1536MiB
```

Start at 1 GiB per job. A larger port estimate takes precedence. Use default to reset.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetMemoryPerJob/SetMemoryPerJob.cr) · [Glossary](#glossary)

### settings target setparallelism (-spa)

Choose automatic, physical or logical CPU scheduling.

`ism settings target setparallelism automatic|physical|logical`

```sh
ism settings target setparallelism physical
```

Physical counts cores. Logical includes sibling threads. Automatic allows extra memory for siblings.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetParallelism/SetParallelism.cr) · [Glossary](#glossary)

### settings target setbuildoptions (-sbo)

Set the compiler flags for the target.

`ism settings target setbuildoptions [flags]`

```sh
ism settings target setbuildoptions "-O2 -march=native -pipe"
```

Pending target setting. Avoid -march=native if the destination CPU differs.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetBuildOptions/SetBuildOptions.cr) · [Glossary](#glossary)

### settings target setarchitecture (-sar)

Set the architecture for the target.

`ism settings target setarchitecture [architecture]`

```sh
ism settings target setarchitecture x86_64
```

Pending target setting. Match the processor that will run the result.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetArchitecture/SetArchitecture.cr) · [Glossary](#glossary)

### settings target setvendor (-sve)

Set the vendor for the target.

`ism settings target setvendor [vendor]`

```sh
ism settings target setvendor pc
```

Pending target setting. This identifies the vendor in the build triplet.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetVendor/SetVendor.cr) · [Glossary](#glossary)

### settings target setoperatingsystem (-so)

Set the operating system for the target.

`ism settings target setoperatingsystem [operatingsystem]`

```sh
ism settings target setoperatingsystem linux
```

Pending target setting. Use the operating system name expected by the toolchain.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetOperatingSystem/SetOperatingSystem.cr) · [Glossary](#glossary)

### settings target setabi (-sa)

Set the ABI for the target.

`ism settings target setabi [abi]`

```sh
ism settings target setabi gnu
```

Pending target setting. The ABI determines how compiled code works with system libraries.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetAbi/SetAbi.cr) · [Glossary](#glossary)

### settings target setname (-sn)

Set the name for the target.

`ism settings target setname [name]`

```sh
ism settings target setname MyLinux
```

Pending target setting. Use a short distribution name.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetName/SetName.cr) · [Glossary](#glossary)

### settings target setfullname (-sfn)

Set the full name for the target.

`ism settings target setfullname [fullname]`

```sh
ism settings target setfullname "My Linux Distribution"
```

Pending target setting. Quote a display name that includes spaces.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetFullName/SetFullName.cr) · [Glossary](#glossary)

### settings target setid (-si)

Set the ID for the target.

`ism settings target setid [id]`

```sh
ism settings target setid mylinux
```

Pending target setting. Choose a stable identifier for scripts.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetId/SetId.cr) · [Glossary](#glossary)

### settings target setrelease (-sr)

Set the release for the target.

`ism settings target setrelease [release]`

```sh
ism settings target setrelease 1
```

Pending target setting. Use the distribution release label.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetRelease/SetRelease.cr) · [Glossary](#glossary)

### settings target setcodename (-scn)

Set the code name for the target.

`ism settings target setcodename [codename]`

```sh
ism settings target setcodename Aurora
```

Pending target setting. Give this release a memorable name.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetCodeName/SetCodeName.cr) · [Glossary](#glossary)

### settings target setdescription (-sd)

Set the description for the target.

`ism settings target setdescription [description]`

```sh
ism settings target setdescription "My Linux Distribution"
```

Pending target setting. Quote a description containing spaces.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetDescription/SetDescription.cr) · [Glossary](#glossary)

### settings target setversion (-sv)

Set the version for the target.

`ism settings target setversion [version]`

```sh
ism settings target setversion 1.0
```

Pending target setting. Use the version displayed to people.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetVersion/SetVersion.cr) · [Glossary](#glossary)

### settings target setversionid (-svi)

Set the version ID for the target.

`ism settings target setversionid [versionid]`

```sh
ism settings target setversionid 1.0
```

Pending target setting. Keep this version identifier predictable for scripts.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetVersionId/SetVersionId.cr) · [Glossary](#glossary)

### settings target setansicolor (-sac)

Set the ANSI colour for the target.

`ism settings target setansicolor [ansicolor]`

```sh
ism settings target setansicolor "1;32"
```

Pending target setting. Quote the terminal colour sequence as one value.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetAnsiColor/SetAnsiColor.cr) · [Glossary](#glossary)

### settings target setcpename (-scpe)

Set the CPE name for the target.

`ism settings target setcpename [cpename]`

```sh
ism settings target setcpename cpe:/o:example:mylinux:1.0
```

Pending target setting. Use the platform identifier assigned to your distribution.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetCpeName/SetCpeName.cr) · [Glossary](#glossary)

### settings target sethomeurl (-shu)

Set the home URL for the target.

`ism settings target sethomeurl [homeurl]`

```sh
ism settings target sethomeurl https://example.org
```

Pending target setting. Replace example.org with your project site.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetHomeUrl/SetHomeUrl.cr) · [Glossary](#glossary)

### settings target setsupporturl (-ssu)

Set the support URL for the target.

`ism settings target setsupporturl [supporturl]`

```sh
ism settings target setsupporturl https://example.org/support
```

Pending target setting. Direct users to the support page.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetSupportUrl/SetSupportUrl.cr) · [Glossary](#glossary)

### settings target setbugreporturl (-sbru)

Set the bug report URL for the target.

`ism settings target setbugreporturl [bugreporturl]`

```sh
ism settings target setbugreporturl https://example.org/issues
```

Pending target setting. Use a page where users can report problems.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetBugReportUrl/SetBugReportUrl.cr) · [Glossary](#glossary)

### settings target setprivacypolicyurl (-sppu)

Set the privacy policy URL for the target.

`ism settings target setprivacypolicyurl [privacypolicyurl]`

```sh
ism settings target setprivacypolicyurl https://example.org/privacy
```

Pending target setting. Link the applicable privacy notice.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetPrivacyPolicyUrl/SetPrivacyPolicyUrl.cr) · [Glossary](#glossary)

### settings target setbuildid (-sbi)

Set the build ID for the target.

`ism settings target setbuildid [buildid]`

```sh
ism settings target setbuildid 20261215
```

Pending target setting. Identify the particular build within a release.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetBuildId/SetBuildId.cr) · [Glossary](#glossary)

### settings target setvariant (-sva)

Set the variant for the target.

`ism settings target setvariant [variant]`

```sh
ism settings target setvariant Desktop
```

Pending target setting. Use the edition name readers will see.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetVariant/SetVariant.cr) · [Glossary](#glossary)

### settings target setvariantid (-svai)

Set the variant ID for the target.

`ism settings target setvariantid [variantid]`

```sh
ism settings target setvariantid desktop
```

Pending target setting. Keep the edition identifier stable for tools.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Settings/Target/SetVariantId/SetVariantId.cr) · [Glossary](#glossary)

## Developer tools

### tools (-t)

Development tools for ISM.

`ism tools`

```sh
ism tools
```

Explore tools for detecting, testing and generating compilation policies. Catalogue updates are automatic.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Tools/Tools.cr) · [Glossary](#glossary)

## System calls

### security syscall (-sy)

Explore system calls and signed permissions.

`ism security syscall [command]`

```sh
ism security syscall search wait
```

Open SystemCalls-Main for descriptions. A permission in a signed record does not prove a call ran.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Syscall/Syscall.cr) · [Glossary](#glossary)

### security syscall search (-se)

Find calls by name or description.

`ism security syscall search [query]`

```sh
ism security syscall search wait
```

Open SystemCalls-Main for descriptions. A permission in a signed record does not prove a call ran.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Syscall/Search/Search.cr) · [Glossary](#glossary)

### security syscall show (-s)

Describe a native system call.

`ism security syscall show [name or number]`

```sh
ism security syscall show wait4
```

Use a name or native number. Resolve conflicting descriptions with SystemCalls-Main:socket.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Syscall/Show/Show.cr) · [Glossary](#glossary)

### security syscall usage (-u)

Find installed software granted a call.

`ism security syscall usage [name]`

```sh
ism security syscall usage wait4
```

Open SystemCalls-Main for descriptions. A permission in a signed record does not prove a call ran.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Security/Syscall/Usage/Usage.cr) · [Glossary](#glossary)

## Compilation policies

### tools detectcompilationpolicy (-d)

Measure a temporary build without installing it. Use withOption=Pass1 to select a pass. withEachOption varies one option at a time.

`ism tools detectcompilationpolicy [software] [withOption=NAME] [withoutOption=NAME] [withEachOption]`

```sh
ism tools detectcompilationpolicy Yajl
```

Enable host CompilationAnalysis first. Check the build count before confirming a series.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Tools/DetectCompilationPolicy/DetectCompilationPolicy.cr) · [Glossary](#glossary)

### tools testcompilationpolicy (-t)

Test a supplied policy or the port policy without installing software. Use withOption=Pass1 to select a pass. withEachOption varies one option at a time.

`ism tools testcompilationpolicy [software] [policy?] [withOption=NAME] [withoutOption=NAME] [withEachOption]`

```sh
ism tools testcompilationpolicy Yajl ./CompilationPolicy.inf
```

Use a candidate file or omit it to test the port policy. A refusal ends the test.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Tools/TestCompilationPolicy/TestCompilationPolicy.cr) · [Glossary](#glossary)

### tools showcompilationpolicyhistory (-s)

List authenticated analysis sessions and their outcomes.

`ism tools showcompilationpolicyhistory [software?]`

```sh
ism tools showcompilationpolicyhistory Yajl
```

Find the session ID, options, pass and result. Omit the name to see all sessions.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Tools/ShowCompilationPolicyHistory/ShowCompilationPolicyHistory.cr) · [Glossary](#glossary)

### tools generatecompilationpolicy (-g)

Create CompilationPolicy.inf here from a completed signed session.

`ism tools generatecompilationpolicy [software or directory] [session?]`

```sh
ism tools generatecompilationpolicy Yajl
```

Choose a completed detection by ID or confirm the latest match. Review the file in the current directory.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Option/Tools/GenerateCompilationPolicy/GenerateCompilationPolicy.cr) · [Glossary](#glossary)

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
