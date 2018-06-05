- CLion Jom (parallel builds):
    - Settings, Build.../Toolchains, Make = `path/to/jom.exe`
![CLion Jom](https://i.imgur.com/OKxRIME.png)

-------

- CLion clcache (lightning-fast partial builds):
    - Settings, Build.../CMake. Foreach(debug, release), click Environment [...] button.
    - `CC=path/to/clcache.exe` (UNTESTED: Settings, Build.../Toolchains, C Compiler = `path/to/clcache.exe`)
    - `CXX=path/to/clcache.exe` (UNTESTED: Settings, Build.../Toolchains, C++ Compiler = `path/to/clcache.exe`)
- To enable clcache server (otherwise uselessly slow), `CLCACHE_SERVER=1` and `CLCACHE_HARDLINK=1` (skip CLCACHE_HARDLINK if j0CC is cloned to different partition from your %userprofile% homedir).
    - Then execute `python-dir\Scripts\clcache-server.exe` before building.
![CLion clcache](https://i.imgur.com/72M3PTz.png)

Regular clcache may enter an infinite loop. I've patched it locally.

clcache may cause invalid builds. https://github.com/frerich/clcache/issues/315