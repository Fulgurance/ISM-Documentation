# How ISM works

Follow a request from the host to the installed files. Each chapter links to the implementation. Select a term in the glossary to revisit its chapter.

[Glossary](#glossary)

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

```sh
ism software search python
```

**How to use it**

A port is a collection of recipes. Open a repository you trust, synchronise it and search for a name. Inspect a match with ism software Python show.

**Why ISM does this**

Keeping the catalogue on the host lets the administrator explore software while a new destination is still empty. The target supplies the installed state.

**What to check**

An available version may have no installed files. Check the selected target and the open ports before assuming a search failure means the package was removed.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Port/Port.cr) · [Glossary](#glossary)

## Requests and settings

```sh
ism settings target setbuildjobs 4
```

**How to use it**

This asks the future system to use four build jobs. The host setting controls builds on the managing machine. Inspect the scope before you change it.

**Why ISM does this**

Pending target changes let you describe the system before its disk is ready. ISM can combine those requests with components and software in one plan.

**What to check**

A higher job count can raise memory use. A target setting cannot supply a tool missing from the host. Compare both scopes if a change appears to have no effect.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/TargetPlan.cr) · [Glossary](#glossary)

## System choices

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

```sh
ism security show sourceauthentication
```

**How to use it**

ISM downloads Sources.inf and Additions.inf over HTTPS and verifies Sources.sig and Additions.sig with the accepted Ed25519 key. Only the two catalogues need signatures.

**Why ISM does this**

Each signed entry identifies the file, its owner, size and SHA-512 digest. ISM checks cached and downloaded bytes before use. This removes two extra requests per file when individual checks were required.

**What to check**

Publish both catalogues together. Sources.inf records the digest of Additions.inf. Increase the generation at renewal and sign again before 90 days. Verify the public key independently on first use.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Mirror/catalogue.py) · [Glossary](#glossary)

## Ordering builds

```sh
ism software Python show
```

**How to use it**

BUILDDEPENDENCIES lists tools needed to build a release. DEPENDENCIES lists requirements the installed program needs to keep. A library can appear in both.

**Why ISM does this**

Make may only be needed to compile a program. A linked library may also be needed every time it runs. Separate lists let cleanup distinguish these roles.

**What to check**

A cycle can require a suitable installed provider or an intermediate build without an optional feature. If neither works, review the provider declarations before excluding anything.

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

```sh
ism version show
```

**How to use it**

Main.cr loads MainLibraries.cr. That file loads the Crystal parser and console extension, then CoreLibraries.cr and the CLI handlers. The installation task requires CoreLibraries.cr directly.

**Why ISM does this**

An explicit import boundary removes the dependency on a comment inside a combined list. The task fingerprint includes the core import lines and the contents of local imports.

**What to check**

Install the matching Crystal sources with the executable. A missing core file prevents task generation. An edit confined to CLI imports no longer changes the core contribution to the fingerprint.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/InstallationTask.cr) · [Glossary](#glossary)

## Workers and checkpoints

```sh
ism software Python showbuildenvironment
```

**How to use it**

Each recipe phase starts in a new process. For a file copy, ISM opens both ends and starts a small Crystal helper for that file. It can read, write and exit. Four transfers can run at once.

**Why ISM does this**

Keeping the helper small limits what it can do if a transfer fails. The manager hashes the result before replacing the destination. Earlier phases can still leave files behind.

**What to check**

Build Runtime.cr with --prelude=empty. Install the executable as /usr/lib/ism/ism-file-worker, owned by root with mode 0755. Its contents contribute to checkpoint validation.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/FileWorker/FileWorker.cr) · [Glossary](#glossary)

## Verified build inputs

```sh
ism security show dependencyimages
```

**How to use it**

ISM checks selected resources against installation evidence. EROFS packages a read-only view. dm-verity checks blocks against a trusted root. OverlayFS combines views.

**Why ISM does this**

Grouping large selections keeps the layer count manageable. Reusing mappings saves setup time. Live resource checks are separate because a cached image cannot report later edits to installed files.

**What to check**

With filesystem isolation enabled and images disabled, ISM uses a private verified copy. Allow extra space. With filesystem isolation off, the normal host or target tree remains visible.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Integrity/ImageMounts.cr) · [Glossary](#glossary)

## Security settings

```sh
ism security show host
```

**How to use it**

Required stops an operation if a protection cannot be supplied. Automatic uses supported protection and reports limitations. Disabled deliberately omits an optional measure.

**Why ISM does this**

A saved profile captures choices. Applying it copies the settings. Editing a saved profile later leaves previously applied choices intact. The host and target can use different settings.

**What to check**

Review the effective settings and dependencies of protections before lowering them. Host changes apply immediately. Target changes appear in the pending plan. Check build history for past conditions.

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

A safe final permission mode cannot constrain what a compiler did earlier. Review build isolation separately. Kernel builds use a private working copy. The manager transfers selected boot files and staged modules separately. Test the complete boot process in a disposable VM.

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
ism security set host compilationmeasurement required
```

**How to use it**

Install the monitor on the host before enabling this setting. Minimal leaves it disabled. Required tests eBPF first and then strace. Automatic reports when both are unavailable. A failed collector stops a running command.

**Why ISM does this**

Bubblewrap holds the command while the host assigns its private cgroup. The kernel counts calls with libbpf. The alternative reads numerical strace output in memory. Both track child processes. Neither changes active permissions.

**What to check**

Keep the host key private. The generator checks signatures, installer identity and context before combining records. Review the candidate by hand. Failed calls can be legitimate probes. The trace covers only paths exercised during the build.

[Host setup](https://github.com/Fulgurance/ISM#measure-a-build) · [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) · [strace](https://man7.org/linux/man-pages/man1/strace.1.html)

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Measurement/Measurement.cr) · [Glossary](#glossary)

## Isolated compilation analysis

```sh
ism tools detectCompilationPolicy Yajl
```

**How to use it**

Run ism security set host compilationanalysis required first. Install and verify dependencies in advance. Detection measures a temporary build. Test enforces the proposed policy. Both inspect staged files and discard them.

**Why ISM does this**

Use withOption=Pass1 for a declared pass. Use withEachOption to vary one option at a time or withAllCombinations for valid combinations. Review the count before confirming. Each build runs separately so previous files cannot affect it.

**What to check**

Find the signed session with showCompilationPolicyHistory. Run ism tools generateCompilationPolicy Yajl in an empty directory. Review CompilationPolicy.inf and test it explicitly. A successful run covers only the paths exercised.

[Source](https://github.com/Fulgurance/ISM/blob/master/ISM/CommandLine/CompilationAnalysis.cr) · [Glossary](#glossary)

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
