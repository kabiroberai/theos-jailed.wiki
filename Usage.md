Make sure that you have [installed](https://github.com/kabiroberai/theos-jailed/wiki/Installation) Theos Jailed before following this guide.

1. Extract and decrypt your target app. Save as a .ipa
* Change to the base directory for your tweak (eg. `cd ~/Desktop`)
* Run `nic.pl` and choose the **jailed** template
* Enter a name for your tweak
* Enter an absolute or relative path to your decrypted .ipa file
* Change into your new tweak directory (eg. `cd ~/Desktop/mytweak`)
* Edit Tweak.xm as necessary
* Run `make info` and follow the instructions to create a Provisioning Profile
* Run `make package install [PROFILE=<your.bundle.id | file.mobileprovision>]`
    * Omit `PROFILE=...` to use Xcode's Wildcard App ID
    * Set `TWEAK_NAME_USE_CYCRIPT=1` to be able to remotely attach to Cycript using `cycript -r hostname:31337`
    * Set `TWEAK_NAME_USE_FISHHOOK=1` to use [fishhook](https://github.com/facebook/fishhook) (remember to `#import <fishhook.h>` as well)