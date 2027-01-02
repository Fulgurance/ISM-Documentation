# ISM installer API

[Contents](#contents)

## Contents

- [Installer phases](#installer-phases)

- [Workspace paths](#workspace-paths)

- [Build commands](#build-commands)

- [Recipe and dependency queries](#recipe-and-dependency-queries)

- [Paths and file operations](#paths-and-file-operations)

- [System settings](#system-settings)

- [Build requirements](#build-requirements)

- [Example](#your-first-installercr)

- [Allowed commands by phase](#allowed-commands-by-phase)

- [Glossary](#glossary)

## Your first Installer.cr

A managed port authenticates the exact committed master tree. For example, a change to Installer.cr or an executable bit requires a new signed approval even when the software version is unchanged. Keep only regular files and directories in a published port. Symlinks, submodules and reserved metadata names are rejected. Publish the new recipe, security maps, configuration and policies together. Keep signing keys and Publication.bin outside the recipe tree. Installer code receives no repository credentials or new privileges.

Keep the recipe and its security declarations together. For example, if Installer.cr changes after a plan was approved, resolve the plan again. ISM reads the installer type from the captured recipe when available. Changes to Locales.inf or Timezones.inf also invalidate the generation, even when no version number changed.

Declare every additional archive in ADDITIONALSOURCES. For example, if a compiler needs a separate library archive, ISM waits for both verified inputs before extraction. Keep the download policy in the host settings. Leave retries, speed checks and cache publication to ISM.

Keep credential entry in ISM. For example, an installer that needs a disk to be opened must leave the prompt to the storage plan. Never put a password in an installer argument, environment variable, diagnostic or build log. The terminal guard and confidential buffers are internal facilities.

Keep recovery under ISM control. For example, if an installation stops after volume activation, the administrator reviews ism plan resolve. An Installer.cr recipe must never format a disk, read recovery credentials, remove a journal or retry storage operations. Stage package files normally and let failures reach the installation handler.

Let ISM manage child lifetimes. For example, run the compiler synchronously in build and keep output in the build directory. A detached helper can be stopped when its operation ends. Keep failure handling in ISM. Installer code cannot authorise an exception to ProcessIsolation.

Leave terminal formatting to ISM. For example, pass compiler flags as plain arguments. ISM highlights flags in settings and formats the software name, installation stage and any failure. Keep colour escape sequences out of recipe values.

```crystal
class Target < ISM::Software

    def configure
        super

        runLocalTool(name: "Configure",
                     arguments: "-p #{stagedPath}usr",
                     path: inSourceBuildPath)
    end

    def prepareInstallation
        super

        runMakeCommand( arguments:  "install",
                    path:       inSourceBuildPath)
    end

end
```

### Follow the two calls

super runs the inherited step. Configure is a local tool declared by this port. The prefix directs output into the staged path. The install target runs in the same writable copy. ISM reviews those files before publication. ISM reuses the reviewed recipe permissions and checks each cached installer before phase execution. Leave failures to ISM.

### Read a method card

An asterisk introduces named arguments. An equals sign in a signature gives the default. Bool means true or false. String means text. A question mark can be part of a method name. Examples show individual calls. Adapt the paths, options and tool permissions to your port.

## Build requirements

Place one optional recommendedLinker beside allowedLinkers in the same BUILDREQUIREMENTS item. Use the exact driver name from the list. A single allowed driver is implicit. For GNU BFD use Bfd in the descriptor and Binutils in the component command.

```yaml
BUILDREQUIREMENTS
    allowedLinkers: Bfd, Lld, Mold, Wild
    recommendedLinker: Wild
```

ISM intersects the allowedLinkers lists that apply to each phase, pass and option. A bootstrap pass requires Bfd. For native builds an allowed administrator choice takes priority, followed by an eligible recommendedLinker, then the first permitted driver in Bfd, Lld, Mold, Wild order. With no matching list, the recipe keeps its own settings. An empty intersection or competing eligible recommendations stops planning.

For example, if a package recommends Wild and permits Mold, an explicit Mold selection wins. If a second rule permits only Bfd during staged installation and both lists allow it, ISM uses Bfd for that phase. Changing a recommendation alone leaves installed binaries in place.

Before recommending a linker for a new release, compare the same build targets with all permitted drivers. Check hardening, exported symbols, dependencies and runtime behaviour against Bfd. If the build ignores the selection or the evidence is inconclusive, omit the recommendation. ISM does no automatic performance profiling.

**Files shared between phases**

An offline installation uses a private mount namespace on a dedicated thread. Once the chroot is ready, Prepare, Configure, Build and PrepareInstallation each get a fresh view of /run, /tmp, /dev/shm and /dev/pts. ISM keeps the parent device, proc and sys mounts within the transaction. Mount isolation alone does not isolate the underlying devices. The existing build isolation policy still applies.

For example, a marker in /run from Configure is unavailable to Build. Keep generated files needed by a later phase in the build directory. Installer processes get a private /run through Bubblewrap. No extra installer declaration or service is required.

**Installer executable protections**

GCC’s Installer.cr is compiled with ordinary Crystal optimisation and mandatory PIE, RELRO, immediate binding and non-executable stack flags. ISM uses GNU ld.bfd for this helper even when the package itself uses Mold. BUILDREQUIREMENTS controls package compilation. Providers do not need to add these flags to installer recipes.

ISM compares the immutable copy with the compiler output digest before inspection and signs the validated content. A changed compiler, reference linker, build flags or source fingerprint changes the cache identity. A valid stale task can be regenerated. An invalid signature stops execution. During one build the installer stays pinned across Prepare, Configure, Build and PrepareInstallation. Each phase runs in its own process with a fresh descriptor. A later build checks the signed file again.

Sealed memory consumes RAM while an installer is pinned. When executable memory files are unavailable, ISM can use a private fs-verity file on compatible executable storage in /var/tmp. This costs additional writes, storage and verification time. ISM stops if neither protection works. A digest mismatch never selects an alternative.

```text
BUILDREQUIREMENTS
    memoryPerJob: 1536MiB
    phases: Configure, Build

    maximumJobs: 1
    phases: PrepareInstallation
```

### Choose limits

memoryPerJob estimates the cost of a single job. ISM uses the larger of your estimate and the administrator’s setting. minimumMemory is a required total after reservation. Use positive whole MiB or GiB.

### Choose processors

maximumJobs is a positive ceiling. parallelism accepts Automatic, Physical or Logical. Physical limits work to cores. Logical allows sibling threads. Read buildJobs at the start of each phase for the effective value.

### Narrow the scope

Use option for one declared feature, passes for installation passes and phases for hooks. Separate list items with a comma and space, and rules with a blank line. Omit a selector to match every value. Keep command-specific restrictions in the recipe.

## Installer phases

### [prepare](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L933)

`prepare`

Prepare the working tree and place declared additions.

```crystal
def prepare
    super
end
```

### [configure](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L939)

`configure`

Set build options and generate build files.

```crystal
def configure
    super
end
```

### [build](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L945)

`build`

Compile the prepared project.

```crystal
def build
    super
end
```

### [prepareInstallation](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L951)

`prepareInstallation`

Write the proposed installation into the staged path.

```crystal
def prepareInstallation
    super
end
```

## Workspace paths

### [stagedPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L873)

`stagedPath` → `String`

Destination tree for files ISM will review before publication.

```crystal
result = stagedPath
```

### [targetPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L879)

`targetPath` → `String`

Root of the selected target, useful in configure arguments.

```crystal
result = targetPath
```

### [toolsPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L885)

`toolsPath` → `String`

Prefix for bootstrap tools.

```crystal
result = toolsPath
```

### [sourcesPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L891)

`sourcesPath` → `String`

Directory for source archives.

```crystal
result = sourcesPath
```

### [workspacePath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L897)

`workspacePath` → `String`

Private directory for this compilation attempt.

```crystal
result = workspacePath
```

### [sourcePath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L903)

`sourcePath` → `String`

Prepared source tree for an out-of-source build.

```crystal
result = sourcePath
```

### [buildPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L909)

`buildPath(entry = "MainBuild")` → `String`

Separate output directory, optionally named.

```crystal
result = buildPath(entry: "Tools")
```

### [inSourceBuildPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L915)

`inSourceBuildPath(entry = "MainBuild")` → `String`

Writable source copy for projects that build in their own tree.

```crystal
result = inSourceBuildPath(entry: "Tools")
```

### [stagingPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L921)

`stagingPath` → `String`

Staging container managed by ISM. Use stagedPath for deliverables.

```crystal
result = stagingPath
```

## Build commands

### [runMakeCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L32)

`runMakeCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Run Make with a target and optional assignments.

```crystal
runMakeCommand(path: buildPath)
```

### [runAutoconfCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L39)

`runAutoconfCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Generate a configure script from Autoconf inputs.

```crystal
runAutoconfCommand(path: inSourceBuildPath)
```

### [runAutoreconfCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L46)

`runAutoreconfCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Refresh the project’s Autotools files.

```crystal
runAutoreconfCommand(arguments: "-fiv", path: inSourceBuildPath)
```

### [runCmakeCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L53)

`runCmakeCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Generate or build a CMake project.

```crystal
runCmakeCommand(arguments: "--build #{buildPath}", path: buildPath)
```

### [runQmakeCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L60)

`runQmakeCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Generate build files for a Qt project.

```crystal
runQmakeCommand(arguments: "#{sourcePath}", path: buildPath)
```

### [runMesonCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L67)

`runMesonCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Set up or operate a Meson build.

```crystal
runMesonCommand(arguments: "compile", path: buildPath)
```

### [runNinjaCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L74)

`runNinjaCommand(arguments = String.new, path = String.new, environment = Hash(String, String).new)`

Build a Ninja target.

```crystal
runNinjaCommand(path: buildPath)
```

### [compileCSource](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L81)

`compileCSource(*, source : String, output : String, type : Symbol)`

Compile one C helper using relative paths inside the build directory.

```crystal
compileCSource(source: "tools/qt-faststart.c", output: "tools/qt-faststart", type: :build)
```

### [runCargoCommand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L88)

`runCargoCommand(arguments : String, path = String.new, environment = Hash(String, String).new)`

Run the Rust package builder.

```crystal
runCargoCommand(arguments: "build --release --frozen", path: inSourceBuildPath)
```

### [decompressFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L95)

`decompressFile(*, file : String, path : String)`

Decompress a relative gzip file in the specified directory.

```crystal
decompressFile(file: "notes.gz", path: buildPath)
```

### [getLocalToolOutput](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L102)

`getLocalToolOutput(*, name : String)` → `String`

Read output from an authorised local tool.

```crystal
result = getLocalToolOutput(name: "ConfigGuess")
```

### [localToolPath](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L108)

`localToolPath(*, name : String)` → `String`

Resolve the location of a declared tool.

```crystal
result = localToolPath(name: "Configure")
```

### [runLocalTool](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L114)

`runLocalTool(*, name : String, path : String, arguments = String.new, environment = Hash(String, String).new)`

Run a tool declared by the port with approved arguments.

```crystal
runLocalTool(name: "Configure", path: inSourceBuildPath, arguments: "-p #{stagedPath}usr")
```

## Recipe and dependency queries

### [requestConfigurationAddition](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L121)

`requestConfigurationAddition(*, path : String, keyword : String, value : String)`

Ask ISM to add a configuration key.

```crystal
requestConfigurationAddition(path: "/etc/app.conf", keyword: "MODE", value: "auto")
```

### [requestConfigurationUpdate](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L128)

`requestConfigurationUpdate(*, path : String, keyword : String, value : String)`

Ask ISM to change a configuration value.

```crystal
requestConfigurationUpdate(path: "/etc/app.conf", keyword: "MODE", value: "auto")
```

### [requestConfigurationRemoval](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L135)

`requestConfigurationRemoval(*, path : String, keyword : String)`

Ask ISM to remove a configuration key.

```crystal
requestConfigurationRemoval(path: "/etc/app.conf", keyword: "MODE")
```

### [additionalSource](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L142)

`additionalSource(*, file : String)` → `String`

Declare each extra input under ADDITIONALSOURCES. For example, use file: Gmp-6.3.0.tar.xz and extract: true in the same record. Call additionalSource(file: "Gmp-6.3.0.tar.xz") for its prepared directory. A plain patch remains a file. ISM handles main source extraction and validates all signed limits. Do not invoke tar or rely on a workspace copy of Sources.tar.xz.

```crystal
result = additionalSource(file: "Gmp-6.3.0.tar.xz")
```

### [prepareCertificateStore](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L148)

`prepareCertificateStore(*, configuration : String, nss : Bool)`

Prepare certificate store data using the requested configuration.

```crystal
additions = additionalSource(file: "Make-Ca-1.16.1-Additions.tar.xz")
prepareCertificateStore(configuration: additions, nss: option(name: "Nss"))
```

### [declareDefaultSymlink](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L155)

`declareDefaultSymlink(path : String, target : String, versionSeries : Int32 | String | Nil = nil)`

Propose a default link for ISM to manage.

```crystal
declareDefaultSymlink(path: "/usr/bin/app", target: "app-2")
```

### [option](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L162)

`option(name : String)` → `Bool`

Check whether a named option is active.

```crystal
result = option(name: "Multilib")
```

### [component](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L168)

`component(name : String)` → `String`

Read the current choice for a component.

```crystal
result = component(name: "C-Library")
```

### [get](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L174)

`get(*, variable : String)` → `String`

Read a build variable.

```crystal
result = get(variable: "CFLAGS")
```

### [variableExists?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L180)

`variableExists?(*, name : String)` → `Bool`

Check whether a variable exists before reading it.

```crystal
result = variableExists?(name: "CFLAGS")
```

### [activeOptionNames](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L186)

`activeOptionNames` → `Array(String)`

List the enabled options.

```crystal
result = activeOptionNames
```

### [extraCxxFlags](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L192)

`extraCxxFlags` → `String`

Read additional C++ compilation flags.

```crystal
result = extraCxxFlags
```

### [linkerFlags](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L198)

`linkerFlags` → `String`

Read flags for the linker.

```crystal
result = linkerFlags
```

### [architecture](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L204)

`architecture` → `String`

Read the architecture or check a particular architecture.

```crystal
result = architecture
```

### [architecture](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L927)

`architecture(architecture : String)` → `Bool`

Read the architecture or check a particular architecture.

```crystal
result = architecture(architecture: "x86_64")
```

### [isGreatestVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L210)

`isGreatestVersion` → `Bool`

Check whether this is the greatest available version.

```crystal
result = isGreatestVersion
```

### [softwareIsInstalled](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L216)

`softwareIsInstalled(softwareName : String)` → `Bool`

Check whether the specified software is installed.

```crystal
result = softwareIsInstalled(softwareName: "Zlib")
```

### [version](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L222)

`version` → `String`

Read this port’s version.

```crystal
result = version
```

### [versionName](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L228)

`versionName` → `String`

Read the combined software name and version, such as Yajl-2.1.0.

```crystal
result = versionName
```

### [name](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L234)

`name` → `String`

Read this software’s name.

```crystal
result = name
```

### [passEnabled](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L240)

`passEnabled` → `Bool`

Check whether an installation pass is active.

```crystal
result = passEnabled
```

### [versionFamily](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L246)

`versionFamily` → `String`

Read the version family.

```crystal
result = versionFamily
```

### [majorVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L252)

`majorVersion` → `Int32`

Read the major version of this release.

```crystal
result = majorVersion
```

### [minorVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L258)

`minorVersion` → `Int32`

Read the minor version of this release.

```crystal
result = minorVersion
```

### [patchVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L264)

`patchVersion` → `Int32`

Read the patch version of this release.

```crystal
result = patchVersion
```

### [softwareVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L270)

`softwareVersion(fullName : String)` → `String`

Read the version of the named software.

```crystal
result = softwareVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [softwareMajorVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L276)

`softwareMajorVersion(fullName : String)` → `Int32`

Read the major version of the named software.

```crystal
result = softwareMajorVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [softwareMinorVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L282)

`softwareMinorVersion(fullName : String)` → `Int32`

Read the minor version of the named software.

```crystal
result = softwareMinorVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [softwarePatchVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L288)

`softwarePatchVersion(fullName : String)` → `Int32`

Read the patch version of the named software.

```crystal
result = softwarePatchVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [dependencyVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L294)

`dependencyVersion(fullName : String)` → `String`

Read the version of a declared dependency.

```crystal
result = dependencyVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [dependencyMajorVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L300)

`dependencyMajorVersion(fullName : String)` → `Int32`

Read the major version of a declared dependency.

```crystal
result = dependencyMajorVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [dependencyMinorVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L306)

`dependencyMinorVersion(fullName : String)` → `Int32`

Read the minor version of a declared dependency.

```crystal
result = dependencyMinorVersion(fullName: "@BaseLibraries-Main:Zlib")
```

### [dependencyPatchVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L312)

`dependencyPatchVersion(fullName : String)` → `Int32`

Read the patch version of a declared dependency.

```crystal
result = dependencyPatchVersion(fullName: "@BaseLibraries-Main:Zlib")
```

## Paths and file operations

### [fileExtension](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L318)

`fileExtension(*, path : String)` → `String`

Get the final filename extension.

```crystal
result = fileExtension(path: "#{buildPath}/notes.txt")
```

### [fileStem](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L324)

`fileStem(*, path : String)` → `String`

Get the last filename without its final extension.

```crystal
result = fileStem(path: "#{buildPath}/notes.txt")
```

### [pathNormalize](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L330)

`pathNormalize(*, path : String)` → `String`

Simplify path components without opening the file.

```crystal
result = pathNormalize(path: "#{buildPath}/notes.txt")
```

### [pathAbsolute?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L336)

`pathAbsolute?(*, path : String)` → `Bool`

Check whether the path starts at the root.

```crystal
result = pathAbsolute?(path: "#{buildPath}/notes.txt")
```

### [pathRelative?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L342)

`pathRelative?(*, path : String)` → `Bool`

Check whether the path is relative.

```crystal
result = pathRelative?(path: "notes.txt")
```

### [pathParts](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L348)

`pathParts(*, path : String)` → `Array(String)`

Split a path into components.

```crystal
result = pathParts(path: "#{buildPath}/notes.txt")
```

### [pathParent](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L354)

`pathParent(*, path : String)` → `String`

Get the immediate parent.

```crystal
result = pathParent(path: "#{buildPath}/notes.txt")
```

### [pathParents](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L360)

`pathParents(*, path : String)` → `Array(String)`

List ancestor paths.

```crystal
result = pathParents(path: "#{buildPath}/notes.txt")
```

### [pathJoin](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L366)

`pathJoin(*, parts : Array(String))` → `String`

Combine path components.

```crystal
result = pathJoin(parts: [buildPath, "obj"])
```

### [pathSibling](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L372)

`pathSibling(*, path : String, name : String)` → `String`

Name another entry in the same directory.

```crystal
result = pathSibling(path: "#{buildPath}/notes.txt", name: "other.txt")
```

### [pathRelativeTo](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L378)

`pathRelativeTo(*, path : String, base : String)` → `String`

Express a path relative to a base.

```crystal
result = pathRelativeTo(path: "#{buildPath}/notes.txt", base: buildPath)
```

### [pathExpand](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L384)

`pathExpand(*, path : String, base : String)` → `String`

Expand a path using a base directory.

```crystal
result = pathExpand(path: "notes.txt", base: buildPath)
```

### [isFile?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L390)

`isFile?(*, path : String, type : Symbol)` → `Bool`

Check for a regular file without following a final link.

```crystal
result = isFile?(path: "notes.txt", type: :build)
```

### [fileExists?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L396)

`fileExists?(*, path : String, type : Symbol)` → `Bool`

Check for a regular file.

```crystal
result = fileExists?(path: "notes.txt", type: :build)
```

### [dirExists?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L402)

`dirExists?(*, path : String, type : Symbol)` → `Bool`

Check for a directory.

```crystal
result = dirExists?(path: "obj", type: :build)
```

### [dirEmpty?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L408)

`dirEmpty?(*, path : String, type : Symbol)` → `Bool`

Check whether the directory contains no entries besides dot entries.

```crystal
result = dirEmpty?(path: "obj", type: :build)
```

### [linkTarget](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L414)

`linkTarget(*, path : String, type : Symbol)` → `String`

Read the destination recorded in a symbolic link.

```crystal
result = linkTarget(path: "notes.txt", type: :build)
```

### [filePermissions](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L420)

`filePermissions(*, path : String, type : Symbol)` → `Int64`

Read the file permission bits.

```crystal
result = filePermissions(path: "notes.txt", type: :build)
```

### [fileModificationTime](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L426)

`fileModificationTime(*, path : String, type : Symbol)` → `Time`

Read when the file was last modified.

```crystal
result = fileModificationTime(path: "notes.txt", type: :build)
```

### [fileEmpty?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L432)

`fileEmpty?(*, path : String, type : Symbol)` → `Bool`

Check for zero length.

```crystal
result = fileEmpty?(path: "notes.txt", type: :build)
```

### [fileReadable?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L438)

`fileReadable?(*, path : String, type : Symbol)` → `Bool`

Check read access.

```crystal
result = fileReadable?(path: "notes.txt", type: :build)
```

### [fileExecutable?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L444)

`fileExecutable?(*, path : String, type : Symbol)` → `Bool`

Check execute access.

```crystal
result = fileExecutable?(path: "notes.txt", type: :build)
```

### [fileWritable?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L450)

`fileWritable?(*, path : String, type : Symbol)` → `Bool`

Check write access.

```crystal
result = fileWritable?(path: "notes.txt", type: :build)
```

### [fileSize](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L456)

`fileSize(*, path : String, type : Symbol)` → `Int64`

Get the file length in bytes.

```crystal
result = fileSize(path: "notes.txt", type: :build)
```

### [fileSame?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L462)

`fileSame?(*, first : String, second : String, type : Symbol)` → `Bool`

Check whether two names identify the same file.

```crystal
result = fileSame?(first: "a.txt", second: "b.txt", type: :build)
```

### [fileSameContent?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L468)

`fileSameContent?(*, first : String, second : String, type : Symbol)` → `Bool`

Compare the bytes in two files.

```crystal
result = fileSameContent?(first: "a.txt", second: "b.txt", type: :build)
```

### [dirSymlinks](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L474)

`dirSymlinks(*, path : String, type : Symbol)` → `Array(String)`

List symbolic links.

```crystal
result = dirSymlinks(path: "obj", type: :build)
```

### [dirFiles](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L480)

`dirFiles(*, path : String, type : Symbol)` → `Array(String)`

List regular files.

```crystal
result = dirFiles(path: "obj", type: :build)
```

### [dirDirectories](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L486)

`dirDirectories(*, path : String, type : Symbol)` → `Array(String)`

List directories.

```crystal
result = dirDirectories(path: "obj", type: :build)
```

### [dirEach](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L492)

`dirEach(*, path : String, type : Symbol, &)`

Yield directory entries to a block.

```crystal
dirEach(path: "obj", type: :build) do |entry|
    fileName = pathBasename(path: entry)
end
```

### [createHardLink](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L504)

`createHardLink(*, path : String, type : Symbol, target : String)`

Give an existing file another name on the same filesystem.

```crystal
createHardLink(path: "copy.txt", type: :build, target: "notes.txt")
```

### [moveDirectory](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L511)

`moveDirectory(*, path : String, type : Symbol, destination : String)`

Relocate a directory within the allowed area.

```crystal
moveDirectory(path: "obj", type: :build, destination: "old")
```

### [discardStagedTimezone](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L518)

`discardStagedTimezone`

Remove staged time zone data handled by ISM.

```crystal
discardStagedTimezone
```

### [isSymlink?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L525)

`isSymlink?(*, path : String, type : Symbol)` → `Bool`

Check whether the entry itself is a link.

```crystal
result = isSymlink?(path: "notes.txt", type: :build)
```

### [isDir?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L531)

`isDir?(*, path : String, type : Symbol)` → `Bool`

Check for a directory.

```crystal
result = isDir?(path: "notes.txt", type: :build)
```

### [pathExists?](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L537)

`pathExists?(*, path : String, type : Symbol)` → `Bool`

Check for a filesystem entry.

```crystal
result = pathExists?(path: "notes.txt", type: :build)
```

### [pathBasename](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L543)

`pathBasename(*, path : String)` → `String`

Get the last path component.

```crystal
result = pathBasename(path: "#{buildPath}/notes.txt")
```

### [pathDirectory](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L549)

`pathDirectory(*, path : String)` → `String`

Get the directory part of a path.

```crystal
result = pathDirectory(path: "#{buildPath}/notes.txt")
```

### [dirMatch](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L555)

`dirMatch(*, path : String, pattern : String, type : Symbol)` → `Array(String)`

Find entries matching a pattern under the chosen directory.

```crystal
result = dirMatch(path: "obj", pattern: "*.so", type: :build)
```

### [dirRecursiveFiles](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L561)

`dirRecursiveFiles(*, path : String)` → `Array(String)`

Collect files below a directory, including nested directories.

```crystal
result = dirRecursiveFiles(path: "#{buildPath}/obj")
```

### [dirContent](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L567)

`dirContent(path : String, matchHidden = false)` → `Array(String)`

List entries with optional hidden names.

```crystal
result = dirContent(path: "#{buildPath}/obj")
```

### [copyFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L573)

`copyFile(path : String, targetPath : String)`

Copy a file to a permitted destination.

```crystal
copyFile(path: "#{buildPath}/notes.txt", targetPath: "#{stagedPath}usr/share/notes.txt")
```

### [copyDirectory](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L580)

`copyDirectory(path : String, targetPath : String)`

Copy a directory tree.

```crystal
copyDirectory(path: "#{buildPath}/obj", targetPath: "#{stagedPath}usr/share/obj")
```

### [moveFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L587)

`moveFile(path : String, newPath : String)`

Relocate or rename a file.

```crystal
moveFile(path: "#{buildPath}/notes.txt", newPath: "#{buildPath}/old.txt")
```

### [createDirectory](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L594)

`createDirectory(path : String)`

Create a directory.

```crystal
createDirectory(path: "#{buildPath}/obj")
```

### [deleteDirectory](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L601)

`deleteDirectory(path : String)`

Remove a directory and its contents. Check the path first.

```crystal
deleteDirectory(path: "#{buildPath}/obj")
```

### [deleteFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L608)

`deleteFile(path : String)`

Remove a file.

```crystal
deleteFile(path: "#{buildPath}/notes.txt")
```

### [createSymlink](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L615)

`createSymlink(target : String, path : String, type : Symbol)`

Create a symbolic link pointing to the supplied target.

```crystal
createSymlink(target: "app-2", path: "#{stagedPath}usr/bin/app", type: :symbolicLink)
```

### [createFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L622)

`createFile(path : String)`

Create a file at the supplied path.

```crystal
createFile(path: "#{buildPath}/notes.txt")
```

### [addMissingFileContent](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L629)

`addMissingFileContent(path : String, data : String)`

Add text when missing.

```crystal
addMissingFileContent(path: "#{buildPath}/notes.txt", data: "enabled=yes\n")
```

### [replaceFileText](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L636)

`replaceFileText(path : String, text : String, newText : String)`

Replace matching text in one file.

```crystal
replaceFileText(path: "#{buildPath}/notes.txt", text: "old", newText: "new")
```

### [replaceMatchingFileLine](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L643)

`replaceMatchingFileLine(path : String, text : String, newLine : String)`

Replace a matching line with new text.

```crystal
replaceMatchingFileLine(path: "#{buildPath}/notes.txt", text: "old", newLine: "enabled=yes")
```

### [replaceFileTextAtLine](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L650)

`replaceFileTextAtLine(path : String, text : String, newText : String,lineNumber : UInt64)`

Replace text on a selected line.

```crystal
replaceFileTextAtLine(path: "#{buildPath}/notes.txt", text: "old", newText: "new", lineNumber: 2_u64)
```

### [deleteFileLine](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L657)

`deleteFileLine(path : String, lineNumber : UInt64)`

Remove a selected line.

```crystal
deleteFileLine(path: "#{buildPath}/notes.txt", lineNumber: 2_u64)
```

### [writeFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L664)

`writeFile(path : String, data : String)`

Write new contents, replacing existing contents.

```crystal
writeFile(path: "#{buildPath}/notes.txt", data: "enabled=yes\n")
```

### [appendToFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L671)

`appendToFile(path : String, data : String)`

Add text at the end of a file.

```crystal
appendToFile(path: "#{buildPath}/notes.txt", data: "enabled=yes\n")
```

### [appendFromFile](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L678)

`appendFromFile(path : String, fromPath : String)`

Append contents from another file.

```crystal
appendFromFile(path: "#{buildPath}/notes.txt", fromPath: "#{buildPath}/extra.txt")
```

### [replaceTextInFiles](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L685)

`replaceTextInFiles(path : String, filename : String, text : String, newText : String)`

Apply a text replacement to matching filenames below a directory.

```crystal
replaceTextInFiles(path: "#{buildPath}/obj", filename: "Makefile", text: "old", newText: "new")
```

### [deleteMatchingFiles](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L692)

`deleteMatchingFiles(path : String, extensions = Array(String).new)`

Remove files with selected extensions below a directory.

```crystal
deleteMatchingFiles(path: "#{buildPath}/obj", extensions: ["tmp"])
```

## System settings

### [securityId](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L699)

`securityId` → `String`

Read the configured security identifier.

```crystal
result = securityId
```

### [autoBuildKernel](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L705)

`autoBuildKernel` → `Bool`

Check automatic kernel build selection.

```crystal
result = autoBuildKernel
```

### [autoDeployServices](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L711)

`autoDeployServices` → `Bool`

Check whether automatic service deployment is enabled.

```crystal
result = autoDeployServices
```

### [buildJobs](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L717)

`buildJobs` → `String`

Get the effective job count for this phase as a numeric string.

```crystal
result = buildJobs
```

### [handleChroot](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L723)

`handleChroot` → `Bool`

Check whether the build runs inside the target root.

```crystal
result = handleChroot
```

### [targetTriplet](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L729)

`targetTriplet` → `String`

Get the target platform triplet.

```crystal
result = targetTriplet
```

### [triplet](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L735)

`triplet` → `String`

Get the build platform triplet.

```crystal
result = triplet
```

### [operatingSystem](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L741)

`operatingSystem` → `String`

Get the configured operating system.

```crystal
result = operatingSystem
```

### [abi](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L747)

`abi` → `String`

Get the application binary interface.

```crystal
result = abi
```

### [systemId](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L753)

`systemId` → `String`

Read the system identifier.

```crystal
result = systemId
```

### [systemName](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L759)

`systemName` → `String`

Read the short system name.

```crystal
result = systemName
```

### [systemFullName](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L765)

`systemFullName` → `String`

Read the full system name.

```crystal
result = systemFullName
```

### [systemRelease](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L771)

`systemRelease` → `String`

Read the system release.

```crystal
result = systemRelease
```

### [systemVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L777)

`systemVersion` → `String`

Read the display version.

```crystal
result = systemVersion
```

### [systemVersionId](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L783)

`systemVersionId` → `String`

Read the machine-readable version identifier.

```crystal
result = systemVersionId
```

### [systemVariant](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L789)

`systemVariant` → `String`

Get the system variant name.

```crystal
result = systemVariant
```

### [systemVariantId](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L795)

`systemVariantId` → `String`

Get the variant identifier.

```crystal
result = systemVariantId
```

### [systemBuildId](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L801)

`systemBuildId` → `String`

Read the system build identifier.

```crystal
result = systemBuildId
```

### [systemCodeName](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L807)

`systemCodeName` → `String`

Get the distribution code name.

```crystal
result = systemCodeName
```

### [systemCpeName](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L813)

`systemCpeName` → `String`

Read the platform identifier used for vulnerability matching.

```crystal
result = systemCpeName
```

### [systemAnsiColor](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L819)

`systemAnsiColor` → `String`

Get the configured terminal colour.

```crystal
result = systemAnsiColor
```

### [systemDescription](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L825)

`systemDescription` → `String`

Read the system description.

```crystal
result = systemDescription
```

### [systemHomeUrl](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L831)

`systemHomeUrl` → `String`

Get the project website.

```crystal
result = systemHomeUrl
```

### [systemSupportUrl](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L837)

`systemSupportUrl` → `String`

Get the support address.

```crystal
result = systemSupportUrl
```

### [systemBugReportUrl](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L843)

`systemBugReportUrl` → `String`

Get the bug reporting address.

```crystal
result = systemBugReportUrl
```

### [systemPrivacyPolicyUrl](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L849)

`systemPrivacyPolicyUrl` → `String`

Get the privacy policy address.

```crystal
result = systemPrivacyPolicyUrl
```

### [mainKernelName](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L855)

`mainKernelName` → `String`

Read the primary kernel name.

```crystal
result = mainKernelName
```

### [mainKernelVersion](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L861)

`mainKernelVersion` → `String`

Read the primary kernel version.

**Kernel source providers**

In a kernel source provider, add embedConfig: true below name: Kernel in COMPONENTS to request embedding when ISM creates a fresh configuration. Use false or omit the field to leave the initial Kconfig choice alone. The field does not require CONFIG_IKCONFIG_PROC or override a saved configuration. Keep localVersion for a distinct release, for example -selinux. Leave boot files and module inventory publication to ISM.

Use ism kernel search CONFIG_IKCONFIG to check embedding. The supplied providers request CONFIG_IKCONFIG=y for fresh defaults. Use ism kernel disable CONFIG_IKCONFIG to opt out or ism kernel enable CONFIG_IKCONFIG to enable it. Choose the built-in mode when prompted. Existing configurations keep their choice. CONFIG_IKCONFIG_PROC controls access through /proc/config.gz separately.

```crystal
result = mainKernelVersion
```

### [kernelSelected](https://github.com/Fulgurance/ISM/blob/master/ISM/Core/Worker/Runtime/Runtime.cr#L867)

`kernelSelected` → `Bool`

Check whether a kernel has been chosen.

```crystal
result = kernelSelected
```

## Allowed commands by phase

### prepare

runLocalTool, runAutoconfCommand, runAutoreconfCommand, runMakeCommand

Prepare inputs here. Use an authorised local helper if a build system needs a project-specific step.

### configure

getLocalToolOutput, runAutoconfCommand, runAutoreconfCommand, runCmakeCommand, runMesonCommand, runQmakeCommand, runLocalTool

The Configure call in the Yajl example belongs here. Use getLocalToolOutput to read output from a declared helper such as ConfigGuess.

### build

localToolPath, runCargoCommand, runCmakeCommand, compileCSource, runLocalTool, runMakeCommand, runMesonCommand, runNinjaCommand

Run the compiler or build system here. Read buildJobs for this phase if an authorised helper needs an explicit count.

### prepareInstallation

runCmakeCommand, decompressFile, runLocalTool, runMakeCommand, runMesonCommand, runNinjaCommand

Stage defaults here. This phase also handles configuration requests and prepareCertificateStore. Leave the live target to ISM.

## Glossary

**Hook** — A method ISM calls at a particular phase. Override only the steps you need. Keep super so that the inherited work runs.

**Workspace** — The private tree for one attempt. Use buildPath for separate output and inSourceBuildPath for a writable source copy. Use the same entry name in later phases.

**Path scope** — For a scoped query, pass a relative path and choose :source, :work, :build or :staged. For example, fileExists?(path: "Makefile", type: :build) checks the active build directory.

**Staged path** — The proposed installation tree. Write the intended files here. Configuration requests need a declared file and key in PrepareInstallation. ISM handles publication.

**Local tool** — A program authorised by the port for a phase. For example, Yajl declares Configure. The analyser checks the recipe and ISM checks arguments before launch.

**Pass** — One step in building a release more than once, often for bootstrap. A rule with passes limited to Pass1 applies only in that pass. A phase belongs to a single pass.
