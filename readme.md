# Magalhães Computer a la Pinto

Back in 2008, Portugal made history with a humble educational laptop called Magalhães. Now, it’s time for the ultimate software update. Lets build a new Magalhães to sail around the world and fulfill the 2008 prophecy! 🚢💻 dynamic, unstoppable, and upgraded.

PS: BTW with Alpine Linux
[In youtube](https://www.youtube.com/@dpinto.engenharia?sub_confirmation=1)

## STEPS

Let's do it. Do it yourself. Do it with your son. Just do it and have fun.

### Download Alpine

[YouTube](https://youtu.be/5rLZKwBe8Ug)

* Go to Alpine Linux site - https://www.alpinelinux.org
* Download the correct iso - https://www.alpinelinux.org/downloads/
* Make the USB boot, put the iso to the USB - sudo dd status=progress conv=fsync if=Image.iso of=/dev/"usbdevice"

### Install Alpine

[YouTube](https://youtu.be/JwYY06PDaGo)

* Boot from the pre made usb
* Login with user root and no passwd
* Run the setup script of Alpine Linux - setup-alpine

### Update stuff

[YouTube](https://youtu.be/WGyY9aaNFwM?is=rQ5fFVv2GHijfwhH)
* Change to roling release (edge) - Edit /etc/apk/repostitories
* Update and upgrade - doas apk upgrade
* add vim - apk add vim
* Let's put a nice kernel in this - doas apk add linux-stable
* For automatic boot from this kernel edit - vim extlinux.conf
* reboot
* Add Nice stuff -  apk add htop fastfetch

### Install Bash

[YouTube](https://youtu.be/tY2RKG21UaY?si=QfKnkw0hUmqnJ7iZ)

* doas apk add bash bash-completion
* edit user name and set the shell to bash - /bin/bash

### Install X.org

[YouTube](https://youtu.be/UIRlslh9GW0)

* Setup udev service - doas setup-devd udev
* Alpine have a nice script - doas setup-xorg-base

### Install SuckLess Terminal (PintoST)

[YouTube](https://youtu.be/UIRlslh9GW0)

* Install git - doas apk add git
* Instal the font that I use - doas apk add font-jetbraind-mono-nerd
* Install base develop tools - doas apk add build-base
* Install development libs for x11 - doas apk add ncurses libx11-dev libxft-dev libxinerama-dev
* Clone my ST - git clone https://github.com/dpnpinto/PintoST
* Install PintoST - cd PintoST && doas make clean install

### Install SuckLess Bar for Windows Manager (PintoDWMBlocks)

[YouTube](https://youtu.be/ZuHRF2fbwkI)

* Clone my DWM Bar - git clone https://github.com/dpnpinto/PintoDWMBlocks
* Install PintoDWMBlocks - cd PintoDWMBlock && doas make clean install
* Copy scripts to .confog - makedir ~/.config/scripts && cp ~/PintoDWMBlocks/scrips/* ~/.config/scrips/
* Change file permitions to execute - chmod 755 ~/.config/scripts/*
  
### Install SuckLess Windows Manager (PintoDWM)

[YouTube](https://youtu.be/jlWA0lHCyVc)

* Clone my repositorie of DWM - git clone https://github.com/dpnpinto/PintoDWM
* Install my PintoDWM - cd PintoDWM && doas make clean install
* Add font emoji - doas apk add font-noto-emoji
* Add keybord map for x - doas apk add setxkbmap
* Add software that is used in PintoDWM - doas apk add mpv maim rofi badwolf pcmanfm

### As promised, let's install a Spectrum emulator on Magalhães

[Youtube](https://youtu.be/ptBDLiD06B0)

* Clone FBZX from rastersoft [Rastersoft](https://www.rastersoft.com/programas/fbzx.html) - git clone https://gitlab.com/rastersoft/fbzx
* Install development libs that he use - doas apk add sdl2-dev pulseaudio-dev alsa-lib-dev pkgconf
  * sdl2-dev - Simple DirectMedia Layer 2
  * pulseaudio-dev - Pulse Audio Lib for Development
  * alsa-lib-dev - Alsa Lib for development
  * pkgconf - Tool that tells your compiler and linker where to find installed libraries (headers and shared objects) and which flags to pass to them.
* Compile the source code -cd fbzx/scr && make
* Install fbzx - cd .. && doas make install
* Change the .profile to start fbzx in tty2
* Download a game from [https://worldofspectrum.net](https://worldofspectrum.net) - wget https://worldofspectrum.net/pub/sinclair/games/c/ChuckieEgg.tzx.zip

### Install a sound server for Magalhaes

#### Prerequisites

##### XDG_RUNTIME_DIR must be set in the running environment

##### D-Bus session bus must be running

##### Non-root user accounts require appropriate groups for desktop usage

##### WirePlumber requires eudev for ALSA device discovery.

* Install Pipewire and wireplumber - apk add pipewire wireplumber
* As many aplications use pulseaudio install pipewire - pulse - apk add pipewire-pulse
* Add Pipewire-alsa to suport alsa aplications to - apk add pipewire-alsa
* Add services Pipewire and Wireplumber to OpenRC
  * rc-update -U add pipewire default
  * rc-update -U add wireplumber default
* Start the servives in OpenRC
  * rc-service -U pipewire start
  * rc-service -U wireplumber start  
* add /usr/libexec/pipewire-launcher to your ~/.xinitrc.

Take back the fun to computers. Install Linux. Any Linux ;)
