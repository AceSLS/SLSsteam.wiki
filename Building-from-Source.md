# Dependencies required for following this guide:

### For the native build:
- make
- g++ (multilib)
- git
- pkg-conf
- Dev package for curl
- Dev package for dbus
- Dev package for LuaJIT (only headers needed, since the source code includes a precompiled static binary)
- Dotnet 9 SDK (for building ticket-grabber & schema-grabber)

### Optional:
- 7z (for creating the release zips)

These come in various packages depending on your distribution.

### For building in docker:
- docker



# Compiling:
To build from source first clone the repository. You have 2 choices, building the latest release version or the development version. Do only one!

To clone the latest stable version:
```bash
git clone "https://github.com/AceSLS/SLSsteam"
```
To clone the latest development version (these get fixes/features sooner, but might or might not be bugged):
```bash
git clone "https://github.com/AceSLS/SLSsteam" --branch dev
```

Afterwards navigate into the newly cloned directory by running
```bash
cd SLSsteam
```

Now to build SLSsteam:
```bash
make
```

Done! Now there should be SLSsteam.so inside the bin directory. You can now continue to the [installation](https://github.com/AceSLS/SLSsteam/wiki/Installation) guide. You can skip over downloading the latest release since you just compiled it yourself.
