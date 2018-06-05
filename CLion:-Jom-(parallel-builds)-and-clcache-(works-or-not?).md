- CLion Jom:
    - Settings, Build.../Toolchains, Make = path/to/jom.exe
![CLion Jom](https://i.imgur.com/OKxRIME.png)

- CLion clcache:
    - Settings, Build.../CMake. Foreach(debug, release), click Environment [...] button.
    - `CC=path/to/clcache.exe`
    - `CXX=path/to/clcache.exe`
    - To enable clcache server (otherwise useless at increasing speed), `CLCACHE_SERVER=1` and (unsure) `CLCACHE_HARDLINK=1`.
![CLion clcache](https://i.imgur.com/72M3PTz.png)