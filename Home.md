**Heads Up!**

This is an _**UNOFFICIAL**_ port by @lonefelidae16 of [ExtraSounds](https://github.com/stashymane/extra-sounds) and [SoundCategories](https://github.com/stashingco/sound-categories).

Any disadvantages along this guide are due to @lonefelidae16.

**Please do not do anything that will inconvenience the original author!**

----

Let’s get started to build ExtraSounds and SoundCategories on your own.

ExtraSounds has dependencies of [ARRP](https://github.com/Devan-Kerman/ARRP) and SoundCategories. Paying close attention to these two dependencies is the shortcut to a successful build.

# Environments and Requirements

Don’t have JDK? Please prepare before trying to build.

<details><summary>OpenJDK 17 (Recommended)...</summary>
<p><a href="https://www.oracle.com/java/technologies/downloads/">Oracle’s distro</a> | <a href="https://learn.microsoft.com/java/openjdk/download">Microsoft’s distro</a></p>

Or install via package manager in your OS.

```sh
$ apt install openjdk-17-jdk  # for Debian-based Linux
$ yum install java-17-openjdk  # for RedHat-based Linux
```
</details>

----

My environment at the time this guide was written was:

* OS:
  * Windows 11
  * Ubuntu Linux 22.04
* JDK:
  * Oracle OpenJDK 64-Bit Server VM (build 17.0.2+8-86)
  * OpenJDK 64-Bit Server VM (build 17.0.6+10-Ubuntu-0ubuntu122.04)
* IDE:
  * IntelliJ IDEA 2022.3.3

This is an example.

# Build SoundCategories project

Get the source code.

```sh
> cd
> git clone https://github.com/lonefelidae16/sound-categories
```

Or access your existing clone, and sync it with the remote.

```sh
> git pull origin dev
```

If you have an IDE that supports the Gradle build toolchain, such as IntelliJ IDEA, open the cloned directory and run build. Otherwise, run the command:

```sh
> cd sound-categories
> ./gradlew build  # for Linux
> gradlew build  # for Windows
```

If you are trying to build for the first time, this may take several minutes.

> BUILD SUCCESSFUL

This green message appears and you can now obtain the artifact, located at `build/libs/soundcategories-[version]+[MCversion].jar`. Please remember the `[version]` and `[MCversion]`. This is used to build for ExtraSounds project.

# Build ExtraSounds project

Get the source code.

```sh
> cd
> git clone https://github.com/lonefelidae16/extra-sounds
```

Or access your existing clone, and sync it with the remote.

```sh
> git pull origin dev
```

Before the build, you must to edit the `build.gradle`.

```groovy
    // TODO: set the correct version of SoundCategories
    modImplementation include("dev.stashy:sound-categories:${project.soundcategories_version}")
```

Change this line like below:

```diff
-   modImplementation include("dev.stashy:sound-categories:${project.soundcategories_version}")
+   modImplementation files("run/soundcategories-1.2.4+1.19.4.jar")
```

Then place the `soundcategories-**.jar` into ExtraSounds’ `run/` directory. If the directory doesn’t exist, create it.

```
extra-sounds/
 \- run/
     \- soundcategories-[version]+[MCversion].jar
```

Let’s build. You can also use the IDE.

```sh
> cd extra-sounds
> ./gradlew build  # for Linux
> gradlew build  # for Windows
```

> BUILD SUCCESSFUL

This green message appears and you can now obtain the artifact, located at `build/libs/extrasounds-[version]+[MCversion].jar`.

Place these two jars, `soundcategories-**.jar` and `extrasounds-**.jar`, into `mods/` directory of your Minecraft game directory.

Yes, ready to launch. Have fun!

# Common errors

This section describes common errors and their workarounds.

----

> &gt; startup failed:<br>
> &gt; General error during conversion: Unsupported class file major version [Java Bytecode Version]

For Java bytecode versions, please refer to this correspondence table: https://javaalmanac.io/bytecode/versions/

This appears if the Java version is too high for the Gradle compatible version. Please try to use lower version of JDK.

----

> &gt; Failed to get file hash of .../extra-sounds/run/soundcategories-**.jar

This appears if the artifact you built doesn’t exist. Please make sure the name you specified is correct and place the jar correctly.

----

> (FabricLoader/Mixin) Mixin apply for mod soundcategories failed soundcategories.mixins.json:GameOptionsMixin from mod soundcategories -> net.minecraft.client.option.GameOptions: org.spongepowered.asm.mixin.transformer.throwables.InvalidMixinException @Shadow field field_1916 was not located in the target class net.minecraft.client.option.GameOptions. Using refmap soundcategories-refmap.json

Build passed, but Minecraft has crashed. This is because you use the incompatible version of SoundCategories. Please [try to build ExtraSounds](#build-extrasounds-project) again.