# Any Distro

Pre requisites:
- 32 bit glibc
- 32 bit OpenSSL
- 32 bit curl

Installation:
- Get latest SLSsteam-Any.7z from [releases](https://github.com/AceSLS/SLSsteam/releases).
- Extract it somewhere, go into the newly created SLSsteam directory and open a terminal there.
- Run ```./setup.sh install``` to install SLSsteam.

Running:

Open Steam from your Desktop Environment's kickstarter.



# Arch Linux

Installation:
- Grab SLSsteam-Arch.pkg.tar.zst from [releases](https://github.com/AceSLS/SLSsteam/releases).
- Open terminal in same folder where you downloaded the file to and run ```sudo pacman -U SLSsteam-Arch.pkg.tar.zst```

Running:

Open SLSsteam or SLSsteam-native from your Desktop Environment's kickstarter.



# SteamOS

Pre requisites:
- Follow the guide for [Any Distro](#any-distro)
- Run SLSsteam once and then enable [SafeMode](https://github.com/AceSLS/SLSsteam/wiki/Configuration#safemode-yesno). **Not doing this risks your device soft bricking when the Steam client updates!**
- Disable readonly mode
- Set a root password
- Run ```ln -sf /usr/lib32/libcurl.so.4 ~/.steam/steam/ubuntu12_32/libcurl.so.4``` in a Terminal

Installation (only required for gamemode):
- Open /usr/bin/steam in your Editor of choice running as root.
- Add ```export LD_AUDIT="/home/deck/.local/share/SLSsteam/SLSsteam.so"``` as the second last line (before the one starting with exec)
- Fully close Steam (if it's open) and make sure it still starts correctly. **Otherwise your Deck will soft brick the next time you reboot your device/switch to gamemode!**

Running:

Start Steam in any way imaginable.



# NixOS (Added & written by [DeveloperMikey](https://github.com/DeveloperMikey))

Installation:
- Add this to your flake inputs:

```nix
sls-steam = {
  url = "github:AceSLS/SLSsteam";
  inputs.nixpkgs.follows = "nixpkgs";
};
```
- Then, add it to your packages

Running:

Run ```SLSsteam``` from the terminal.