# Installation Guide

This guide will walk you through installing CraftLib on your Minecraft server and preparing your plugins to use it correctly.

---

## Step 1: Install CraftLib Plugin

CraftLib is a standalone plugin that must be installed **on the server** before any plugins that depend on it.

* Download the latest CraftLib plugin JAR from the [Releases page](https://github.com/theprogmatheus/craftlib/releases) or your preferred source.
* Place the `CraftLib.jar` file inside your server’s `plugins` folder.
* Restart or start your server to load CraftLib.

---

## Step 2: Declare Dependency in Your Plugin

For your plugin to use CraftLib’s dynamic dependency loading, you **must** declare it as a dependency in your `plugin.yml`:

```yaml
depend: [CraftLib]
```

This ensures your plugin will only be enabled **after** CraftLib has loaded and provided all required libraries.

---

## Step 3: Declare Runtime Libraries (in plugin.yml)

Inside your plugin’s `plugin.yml`, add a `craftlib` section listing the libraries and repositories you want to load at runtime:

```yaml
craftlib:
  repositories:
    - https://jitpack.io
    - https://repo.maven.apache.org/maven2
  libraries:
    - org.apache.commons:commons-lang3:3.12.0
    - com.github.User:LibraryName:VERSION
```

CraftLib will automatically resolve and load these dependencies **before** your plugin’s `onEnable()` method runs.

---

## Step 4: JVM Requirements and Flags

* CraftLib requires **Java 8 or higher**.
* If you are running your server on **Java 16 or newer**, it is **highly recommended** to start your server with the following JVM argument to enable classloader injection:

```
--add-opens java.base/java.net=ALL-UNNAMED
```

This flag allows CraftLib to inject dependencies cleanly and safely, fully isolating them in your plugin’s classloader.

---

## Important Notes

* Without the `--add-opens` flag on Java 16+, CraftLib falls back to using a shaded helper plugin to load dependencies. This fallback can cause dependency conflicts between plugins.
* The fallback system is planned to be **removed in future versions**, making the use of `--add-opens` practically mandatory for servers running Java 16+.
* Always ensure CraftLib is installed and loaded before your plugins that depend on it, or they may fail to start properly.

---

## Next Step

Ready to see CraftLib in action? Head over to the **[Usage Guide](Usage-Guide)** to learn how to declare dependencies and use them in your code!