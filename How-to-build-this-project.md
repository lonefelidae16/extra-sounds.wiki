# Guide to Build

Let’s get started to build ExtraSounds and SoundCategories on your own. With some Terminal knowledge.

ExtraSounds has dependencies of [ARRP](https://github.com/Devan-Kerman/ARRP) and SoundCategories. Paying close attention to these two dependencies is the shortcut to a successful build.

> [!Note]
> Since 1.20.6-build.1, the dependency of the ARRP project has removed.
>
> If there is some inconvenience, or ARRP is ported to the latest version of Minecraft and is seen as more versatile, this dependency may be restored.

> [!WARNING]
> 
> Minecraft Java Edition has been deobfuscated since version 26.1, and
> ExtraSounds cannot support 1.x and 26.x simultaneously.
> 
> For more information, please check [issue #32](https://github.com/lonefelidae16/extra-sounds/issues/32).

## Environments and Requirements

Don’t have JDK? Please prepare before trying to build.

<details><summary>OpenJDK 25 (Recommended)...</summary>
<p><a href="https://www.oracle.com/java/technologies/downloads/">Oracle’s distro</a> | <a href="https://learn.microsoft.com/java/openjdk/download">Microsoft’s distro</a></p>

Or install via package manager in your OS.

```sh
$ apt install openjdk-25-jdk  # for Debian-based Linux
$ yum install java-25-openjdk  # for RedHat-based Linux
```
</details>

----

My environment at the time this guide was written was:

* OS:
  * Windows 11
  * Ubuntu Linux 24.04
* JDK:
  * Oracle Java HotSpot(TM) 64-Bit Server VM (build 25.0.1+8-LTS-27)
  * OpenJDK 64-Bit Server VM (build 25.0.1+8-Ubuntu-124.04)
* Git:
  * version 2.43.0
* IDE:
  * IntelliJ IDEA 2025.3.1

This is an example.

## Build SoundCategories project

No longer required :)

## Build ExtraSounds project

> [!Important]
> SoundCategories project is included as a git-submodule and is empty when you retrieved as an archive (zipball or tarball), so please use git functionality.

1. Prepare the source code. From here, type in some commands. Open a Command Prompt, PowerShell or Terminal on your OS.
   <details><summary>I’m new of this fork (Click to expand)...</summary>
   Welcome here! Let’s clone the entire source.

   ```sh
   > cd C:\path\to\your\working\directory
   > git clone --recursive https://github.com/lonefelidae16/extra-sounds
   > cd extra-sounds
   ```
   </details>

   <details><summary>I already have a clone (Click to expand)...</summary>
   Hello again! Commits may be piling up, so access your existing clone and sync it with the remote.

   ```sh
   > cd C:\path\to\your\extra-sounds
   > git fetch
   > git checkout origin/dev
   > git submodule init
   > git submodule update
   ```
   </details>

> [!Tip]
> “Oops, I cloned without specifying the `--recursive` option! Should I remove this directory and clone once more?”
>
> If this happens, please calm down, and execute the following commands in your extra-sounds directory:
> ```sh
> > git submodule init
> > git submodule update
> ```
> These commands are useful to sync the remote repository containing submodules. `init` is needed only for the first time, `update` is required each time after a refs is changed such as `checkout` run.<br>
> Both commands are written in this wiki when a submodule needs to be updated, but the `init` command can be omitted if already registered. Of course, no matter how many times you run `init`, there are no disadvantages.
>
> If you get the following results, you’ve succeeded. Let’s move on to the next step:
> ```
> > git submodule init
> Submodule 'sound-categories' (https://github.com/lonefelidae16/sound-categories.git) registered for path 'sound-categories'
> 
> > git submodule update
> Cloning into 'C:/path/to/your/extra-sounds/sound-categories'...
> Submodule path 'sound-categories': checked out '(commit hash)'
> ```

2. (Optional) Now the latest source is ready, and you can skip this step.<br>
   If you want a specific version instead of the latest source, let’s check out its tag name.

   Tags can be listed with the following command:
   ```sh
   > git tag -l
   ```
   Press <kbd>q</kbd> to exit.

   For example, to build 1.20.4-build.3:
   ```sh
   > git fetch
   > git checkout stable/1.20.4-build.3
   > git submodule init
   > git submodule update
   ```

   To build 1.21-build.4:
   ```sh
   > git fetch
   > git checkout v3/1.21-build.4
   > git submodule init
   > git submodule update
   ```

3. Okay, let’s build. If you have an IDE that supports the Gradle build toolchain, such as IntelliJ IDEA, open your prepared directory and run build. Otherwise, run the command:
   ```sh
   > ./gradlew build  # for Linux
   > gradlew build  # for Windows Command Prompt
   > .\gradlew.bat build  # for Windows PowerShell
   ```

> [!Note]
> Since v3, there are too many dependencies and the Gradle build task is taking a long time, so I’m going to prepare coffee. It’s time for a break ☕

> $\color{green}\textsf{BUILD SUCCESSFUL}$

This green message appears and you can now obtain the artifact, located at `build/libs/extrasounds-[version]+[revision]~lonefelidae16.jar`.

Place this into `mods/` directory of your Minecraft game directory. Make sure installing [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) if you want to run on Fabric, or [QSL](https://www.curseforge.com/minecraft/mc-mods/qsl) if you want to run on Quilt, together.

Yes, that’s all and ready to launch. Have fun!

## Common errors

This section describes common errors and their workarounds.

----

> &gt; Could not resolve all dependencies for configuration ':mainCompileDependencyResolve'.<br>
> &nbsp;&nbsp;&gt; A problem occurred configuring project ':logics'.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&gt; Could not resolve all dependencies for configuration ':logics:mainCompileDependencyResolve'.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&gt; A problem occurred configuring project ':sound-categories'.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&gt; Failed to setup Minecraft, java.io.IOException: Failed to process jar when running jar processor: fabric-loom:access-widener - Expected official namespace for access widener entry, found: named in mod: soundcategories-mc1_18-module

After building ExtraSounds 3.0.0+1.x, attempting to build 3.0.0+26.1 or later will result in this error. Try removing all `es1.x` directories under `versioned`, and all `sc1.x` directories under `sound-categories/versioned`.

If this issue still persists, delete all versioned directories and run the command `git reset --hard` on both projects ExtraSounds and SoundCategories.

----

> .../.gradle/loom-cache/remapped_mods/net_fabricmc_yarn_1_21_pre4_1_21_pre4_build_3_v2/net/fabricmc/fabric-api/fabric-game-rule-api-v1/1.0.52+6573ed8c7c/fabric-game-rule-api-v1-1.0.52+6573ed8c7c.jar: The process cannot access the file because it is being used by another process.

This appears when multiple Gradle daemon processes access the file at the same time, such as a Gradle version change during Gradle sync. Try terminating all daemon processes.

For Linux OS:

```sh
$ kill -9 $(ps a | grep gradle | awk {'print $1'})
```

----

> &gt; startup failed:<br>
> &gt; General error during conversion: Unsupported class file major version [Java Bytecode Version]

For Java bytecode versions, please refer to this correspondence table: https://javaalmanac.io/bytecode/versions/

This appears if the Java version is too high for the Gradle compatible version. Please try to use lower version of JDK.

----

> (FabricLoader) Incompatible mod set!<br>
> Unmet dependency listing:<br>
> &dash; Mod 'ExtraSounds' (extrasounds) 2.3.1+1.19.4 requires any version of soundcategories, which is missing!

Build passed, but Fabric Loader cannot resolve dependencies. This may happen when executing the `:runClient` Gradle task. Maybe the ExtraSounds’ `build.gradle` is corrupt, or SoundCategories project doesn’t exist. Please sync your project with the remote, then sync the Gradle files on your IDE. If you cannot get solved, please [make an issue](https://github.com/lonefelidae16/extra-sounds/issues/new/choose) and share it with us.

----

> (FabricLoader/Mixin) Mixin apply for mod soundcategories failed soundcategories.mixins.json:GameOptionsMixin from mod soundcategories -> net.minecraft.client.option.GameOptions: org.spongepowered.asm.mixin.transformer.throwables.InvalidMixinException @Shadow field field_1916 was not located in the target class net.minecraft.client.option.GameOptions. Using refmap soundcategories-refmap.json

Build passed, but Minecraft has crashed. This is because you use the incompatible version of SoundCategories. Please [try to build ExtraSounds](#build-extrasounds-project) again.

----

> (FabricLoader/Metadata) Mod &ast;&ast;&ast; uses the version <span>$</span>{version} which isn't compatible with Loader's extended semantic version format (Could not parse version number component '<span>$</span>{version}'!), SemVer is recommended for reliably evaluating dependencies and prioritizing newer version<br>
> ...<br>
> (FabricLoader/Mixin) Mixin prepare for mod &ast;&ast;&ast; failed preparing &ast;&ast;&ast; in &ast;&ast;&ast;.mixins.json: org.spongepowered.asm.mixin.transformer.throwables.InvalidMixinException The specified mixin 'some.mods.Class' was not found<br>
> (FabricLoader) A mod crashed on startup!

Build passed, but Fabric Loader cannot obtain the Mod Metadata. This is because you use the jar that does not contain required metadata, such as `sources.jar`. Please make sure you use the compiled artifact instead of sources binary.