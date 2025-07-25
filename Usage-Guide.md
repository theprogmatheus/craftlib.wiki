# 📖 Usage Guide

CraftLib empowers plugin developers to use external libraries as if they were bundled inside their plugin — without bloating the JAR or fighting with shading tools.

This guide walks you through how to declare, use, and manage your dependencies at runtime with zero boilerplate.

---

## ✅ 1. Declaring Dependencies

Simply add a `craftlib` section in your `plugin.yml` file:

```yaml
name: "MyAwesomePlugin"
main: "com.example.myplugin.MyAwesomePlugin"
version: "1.0.0"
depend: ["CraftLib"]

craftlib:
  libraries:
    - org.apache.commons:commons-lang3:3.12.0
    - com.github.User:LibraryName:VERSION
  repositories:
    - https://jitpack.io
```

> ☝️ **Don't forget:** you *must* declare `depend: ["CraftLib"]` to ensure that CraftLib loads and resolves everything **before your plugin's `onEnable()` runs**.

---

## 🛠️ 2. Using the Libraries

Once declared, CraftLib will resolve and inject the libraries **before your plugin gets enabled**, so you can use them right away:

```java
import org.apache.commons.lang3.StringUtils;

public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        getLogger().info("Empty? " + StringUtils.isEmpty("CraftLib rocks!"));
    }
}
```

> No reflection, no extra setup, no hacks. Just code and go.

---

## 🔄 3. How and When it Works

CraftLib operates fully during its `onLoad()` phase, before any dependent plugin's `onEnable()`.

### Behind the scenes:

* Libraries are downloaded **synchronously**.
* Classloaders are modified directly (with `URLClassLoader.addURL`) for plugin isolation.
* Logs are printed as dependencies are resolved:

```text
[CraftLib] [PluginTemplate] Starting to resolve 7 dependencies...
[CraftLib] [PluginTemplate] Resolved 5 artifacts for: org.mongodb:mongodb-driver-sync:5.5.1
[CraftLib] [PluginTemplate] Finished resolving all dependencies.
[CraftLib] [PluginTemplate] 36 dependencies were injected into plugin ClassLoader.
```

> 🧠 You can also use the libraries safely from `onLoad()` if needed.

---

## 📦 4. Compiling Your Plugin

At compile time, you still need to include your dependencies in your build system (Maven, Gradle, etc), but mark them as `provided` or `compileOnly` so they're **not bundled**:

### Example (Maven):

```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-lang3</artifactId>
  <version>3.12.0</version>
  <scope>provided</scope>
</dependency>
```


### Example (Gradle):

```js
compileOnly('org.apache.commons:commons-lang3:3.12.0')
```

CraftLib will handle the runtime part for you.

---

## 🔓 5. JVM Compatibility

CraftLib works on **Java 8+**, but on **Java 16 and above**, JVM module restrictions block reflective access to `URLClassLoader`.

To avoid this, you must launch your server with:

```bash
--add-opens java.base/java.net=ALL-UNNAMED
```

like this:

```bash
java --add-opens java.base/java.net=ALL-UNNAMED -jar youServerJar.jar
```

This allows CraftLib to inject libraries directly into your plugin's classloader, keeping everything isolated and conflict-free.

> 🚨 If this flag is not present, CraftLib will attempt a fallback using a shared helper plugin (`CraftLibs`), but this is **deprecated** and **may be removed in future versions**.

---

## 🌍 6. Repository Support

CraftLib supports any standard Maven-compatible repository. The following are included by default:

* Maven Central
* JitPack
* Sonatype OSS / Releases
* CodeMC
* SpigotMC
* PaperMC

If your library is hosted elsewhere, just add the repository under `craftlib.repositories` in your `plugin.yml`.

---

## 🧠 Tips & Best Practices

* Avoid using CraftLib for **native libraries** or those requiring complex JPMS access.
* Keep each plugin’s dependencies isolated. Don’t rely on global/shared libraries.
* Use `provided` scope during compilation, or `compileOnly` on Gradle.
* Test library loading by printing version strings or running test code inside `onEnable()`.

---

## 🚀 What’s Next?

👉 Now that you know how to declare and use libraries, check out the **[Configuration Reference](Configuration.md)** to learn more about advanced options and internal mechanics.