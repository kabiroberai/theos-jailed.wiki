Theos Jailed is a module for Theos designed to work with apps on non-jailbroken iOS devices. For the original (iOS 8/9) theos-jailed, see https://github.com/BishopFox/theos-jailed.

## Features
* You use it just as you would for a regular tweak (edit Tweak.xm and then `make package install`)
* It patches App Store apps (.ipa files) to load your tweak, Cycript, etc
* It re-signs the patched app using your Apple iOS Developer certificate
* You can then easily (re)install the patched app to your jailed device
* You can remotely attach to Cycript using `cycript -r hostname:31337`
* You can use [FLEX](https://github.com/Flipboard/FLEX) to explore your target app on-device
* You can easily convert your tweak into an Extensify Exo (set `PACKAGE_FORMAT=exo`)

To begin developing your first jailed tweak, head over to [Installation](https://github.com/kabiroberai/theos-jailed/wiki/Installation).