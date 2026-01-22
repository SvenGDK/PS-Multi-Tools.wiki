# Welcome to the PS Multi Tools wiki!

Select a page on the right for information & guidance.

## Requirements
- Windows x64
  - [.NET Desktop Runtime 9 x64](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.23-windows-x64-installer)
  - Visual C++ Redistributable for Visual Studio 2015-2022 ([x86](https://aka.ms/vs/17/release/vc_redist.x86.exe) + [x64](https://aka.ms/vs/17/release/vc_redist.x64.exe))
  - Visual C++ Redistributable for Visual Studio 2013 ([x86](https://aka.ms/highdpimfc2013x86enu) + [x64](https://aka.ms/highdpimfc2013x64enu))
  - Visual C++ Redistributable for Visual Studio 2012 ([x86](https://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x86.exe) + [x64](https://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x64.exe))
  - Visual C++ Redistributable for Visual Studio 2010 ([x86](https://download.microsoft.com/download/1/6/5/165255E7-1014-4D0A-B094-B6A430A6BFFC/vcredist_x86.exe) + [x64](https://download.microsoft.com/download/1/6/5/165255E7-1014-4D0A-B094-B6A430A6BFFC/vcredist_x64.exe))
  - Visual C++ Redistributable for Visual Studio 2008 ([x86](https://download.microsoft.com/download/5/D/8/5D8C65CB-C849-4025-8E95-C3966CAFD8AE/vcredist_x86.exe) + [x64](https://download.microsoft.com/download/5/D/8/5D8C65CB-C849-4025-8E95-C3966CAFD8AE/vcredist_x64.exe))
- Debian/Mint/Ubuntu/...
  - ```sudo apt-get install dotnet-runtime-9.0 curl gpg wget libice6 libsm6 libx11-6 libfontconfig1 xorriso libusb-1.0-0 wine winetricks ufw```
- Arch
  - ```sudo pacman -Syu dotnet-runtime-9.0 awk wget libice libsm libx11 fontconfig freetype2 ttf-dejavu libglvnd libisoburn libusb wine wine-gecko wine-mono winetricks ufw```
- Fedora
  - ```sudo dnf install dotnet-runtime-9.0 awk curl gpg wget libICE libSM libX11 fontconfig freetype xorriso libusb1 wine winetricks ufw```
- FreeBSD
  - ```sudo pkg install libskiasharp-2.88.3_2 lang/dotnet devel/libepoll-shim x11/libICE x11/libSM x11-fonts/fontconfig x11-toolkits/libgdiplus xdg-utils wine wine-gecko wine-mono winetricks ufw```
  - Enable Linux binary compatibility using
    - ```sysrc linux_enable="YES"```
    - ```service linux start```
  - ```sudo pkg install linux_base-rl9 linux-rl9-icu-67.1_2 linux-rl9-fontconfig-2.14.0_2 linux-rl9-freetype-2.10.4_3 linux-rl9-wget-1.21.1_1 linux-rl9-ffmpeg-libs-5.1.6_3 linux-rl9-dbus-libs-1.12.20_3 linux-rl9-at-spi2-atk-2.38.0_1 linux-rl9-atk-2.36.0_1 linux-rl9-cups-libs-2.3.3_8 linux-rl9-libxkbcommon-1.0.3_2 linux-rl9-alsa-lib-1.2.13```
- macOS
  - [homebrew](https://brew.sh/) and [wine](https://gitlab.winehq.org/wine/wine/-/wikis/MacOS)
- Additional for all Linux distros, FreeBSD & macOS
  - ```winetricks vcrun2008 vcrun2010 vcrun2012``` (not as root)
  - ```sudo chmod -R a+wx *``` inside the extracted PS Multi Tools folder
  - macOS: ```sudo xattr -rd com.apple.quarantine *``` OR ```sudo xattr -rd com.apple.quarantine PSMultiTools.app``` to remove quarantine

> [!NOTE]
> You can leave out the following packages :
> - ```libisoburn``` / ```xorriso``` if you don't want to burn discs using PS Multi Tools
> - ```libusb``` / ```libusb1``` / ```libusb-1.0-0``` if you don't want to use the PS2 Memory Card Manager
> - ```wine, wine-gecko, wine-mono & winetricks``` if you don't want to create PKG files
> - ```ufw``` if you don't want to send PKG files from your PC

## Additional Drivers for Windows
Some specific tools also need following drivers installed:
- PSX Games/Homebrew Installer: [NBD + Dokan Driver](https://github.com/SvenGDK/PSX-XMB-Manager/wiki/Required-Drivers)
- PS4 PPPwner: [Npcap](https://npcap.com/dist/npcap-1.81.exe)

## Additional Runtimes for Windows
When running emulators you should always keep your graphics driver up-to-date and install the 
- [DirectX 9 Runtime Web Installer](https://www.microsoft.com/en-us/download/details.aspx?id=35) in case you want to use DirectX 9.
