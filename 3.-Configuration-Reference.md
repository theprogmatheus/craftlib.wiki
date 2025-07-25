# Configuration Reference

> CraftLib is designed to be plug & play — most of the time, no configuration is required.

However, this page explains the few settings and behaviors you **might** want to know when integrating CraftLib into your plugin.

---

## Where is the configuration file?

There is **no standalone `craftlib.yml`**.

CraftLib currently uses the standard `plugin.yml` of your plugin.
You can optionally declare your dependencies there (see the Integration Guide), but no other configurations are supported yet.

---

## Declaring Dependency Versions

CraftLib supports **manual declaration of library versions** using Maven-style coordinates:

```
groupId:artifactId:version
```

This works **only in classloader injection mode**, which is the default and recommended way.

> ⚠️ When using the **fallback shaded-jar mode**, version matching is not strict.
> CraftLib will resolve the **first class found** in the classpath that matches the requested library — **regardless of version**.

---

## Where are the JARs stored?

All JARs downloaded or injected by CraftLib are saved inside the plugin folder structure:

* `plugins/CraftLib/libraries/` → Local Maven-style repository
* `plugins/CraftLib/libraries.jar` → Used **only** in shaded fallback mode

This allows multiple plugins to reuse the same libraries and avoid redownloading.

---

## How does CraftLib handle multiple versions?

CraftLib supports **side-by-side version caching**.

If two plugins request the **same library** but with **different versions**, both versions will be stored independently in the local cache:

```
plugins/
  CraftLib/
    libraries/
      com/
        example/
          mylib/
            1.0/
              mylib-1.0.jar
            1.2/
              mylib-1.2.jar
```

Each plugin will receive the exact version it asked for — as long as you're using **classloader injection mode**.

---

## Future Plans

A centralized `craftlib.yml` file is planned for advanced configurations such as:

* Custom cache location
* Mirror repositories
* Forced version conflict resolutions
* Blacklisting or whitelisting dependencies

But for now, simplicity wins.

---

Need help or found a bug?
Open an issue on GitHub or join the community — we're still early but excited to grow together.