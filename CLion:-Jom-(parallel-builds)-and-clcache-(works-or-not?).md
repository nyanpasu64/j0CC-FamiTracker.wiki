- CLion Jom:
    - Settings, Build.../Toolchains, Make = path/to/jom.exe
![CLion Jom](https://i.imgur.com/OKxRIME.png)

- CLion clcache:
    - Settings, Build.../CMake. Foreach(debug, release), click Environment [...] button.
    - Add `CLCACHE_SERVER=1` and (unsure) `CLCACHE_HARDLINK=1`.
![CLion clcache](https://i.imgur.com/72M3PTz.png)