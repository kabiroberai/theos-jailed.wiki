## Requirements
* iOS device
* Apple Developer account
* Xcode with the iOS SDK
* Patience and luck

## Installation
1. [Install and configure Theos](https://github.com/theos/theos/wiki/Installation)
* Extract and decrypt your target app. Save as a .ipa
* Clone this project to your computer (use `git clone --recursive` because the repository has submodules)
* Install the module and template by runnning `./install`
* Install [**optool**](https://github.com/alexzielenski/optool/releases/latest) and [**ios-deploy**](https://github.com/phonegap/ios-deploy#installation) in any directory in your PATH

## Updating Theos Jailed
Like Theos, Theos Jailed utilises a [rolling release](https://en.wikipedia.org/wiki/Rolling_release) model, meaning the latest commit to the Git repo is the latest version available. You can update Theos Jailed by running `./update` in the directory where you initially cloned the repository. You should do this every once in a while to keep the repository up to date with the latest changes in Theos.