# Any Distro

Pre requisites:
- 32 bit glibc
- 32 bit OpenSSL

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
- Follow the guide for [Any Distro](https://github.com/AceSLS/SLSsteam/wiki/_new#any-distro).
- Run SLSsteam once and then enable [SafeMode](https://github.com/AceSLS/SLSsteam/wiki/Configuration#safemode-yesno). **Not doing this risks your device soft bricking when the Steam client updates!**
- Disable SteamOS' readonly mode
- Set a root password

Installation (only required for gamemode):
- Open /usr/bin/steam-jupiter in your Editor of choice running as root.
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



# Bazzite (Added & written by [Bota334](https://github.com/Bota334))

Check out [this](https://github.com/AceSLS/SLSsteam/issues/32#issuecomment-3610154500) issue for a script and instructions.