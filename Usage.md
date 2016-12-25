## General usage
Make sure that you have [installed](https://github.com/kabiroberai/theos-jailed/wiki/Installation) Theos Jailed before following this guide.

1. Extract and decrypt your target app. Save as a .ipa
* Change to the base directory for your tweak (eg. `cd ~/Desktop`)
* Run `nic.pl` and choose the **jailed** template
* Enter a name for your tweak
* Enter an absolute or relative path to your decrypted .ipa file
* Change into your new tweak directory (eg. `cd ~/Desktop/mytweak`)
* Edit Tweak.xm as necessary
* Run `make info` and follow the instructions to create a Provisioning Profile
* Run `make package install [PROFILE=<your.bundle.id | file.mobileprovision>]`. Omit `PROFILE=...` to use Xcode's Wildcard App ID

**Note**: Unless specified otherwise, the rest of this page requires that you `cd` into your tweak's root directory before running any commands.

## Adding Resources
If you want to add custom resources to your project, you can create a `Resources` folder, and add any files to it. If you add an `Info.plist` file to `Resources`, its keys will be **merged** with the app's `Info.plist`. However, since the most common use of merging an `Info.plist` is setting a custom display name and bundle ID, you can also do that using the `DISPLAY_NAME` and `BUNDLE_ID` variables.

Since Theos Jailed merges the `Resources` folder with the app's root directory, it will override any existing files with a clashing name. Due to this, it is highly recommended that you create a `<tweak name>.bundle` folder in `Resources` to add custom files. To access your tweak's bundle, add the following to the top of `Tweak.xm`:

```objc
NSBundle* const kTweakBundle = [NSBundle bundleWithPath: [[NSBundle mainBundle] pathForResource: @"tweak name" ofType: @"bundle"]];
```

And to access files inside the bundle, use:

```objc
[kTweakBundle pathForResource: @"name" ofType: @"extension"]
```

## Using builtin addons
The following variables can be set either in `Makefile` or when running the `make` command (`make [...] VARIABLE=value`). Replace `TWEAK_NAME` with your tweak's name, spelled exactly the way it is in `Makefile`. Run `grep TWEAK_NAME Makefile` to see the tweak name.
### Cycript
Set `TWEAK_NAME_USE_CYCRIPT=1` to be able to remotely attach to Cycript using `cycript -r hostname:31337`.
### Fishhook
Set `TWEAK_NAME_USE_FISHHOOK=1` to use [fishhook](https://github.com/facebook/fishhook). Remember to `#import <fishhook.h>` as well.
### FLEX
Set `TWEAK_NAME_USE_FLEX=1` to use [FLEX](https://github.com/Flipboard/FLEX).
### Extensify Exo
Set `PACKAGE_FORMAT=exo` to package your project as an [Extensify](https://extensify.io/) Exo instead of a .ipa.

**Note**: The FLEX and Cycript addons are themselves Theos Jailed tweaks that are automatically triggered. If you want to modify them, you may do so by editing the respective tweak in the `addons` directory in the root of this repository, and then running `make`.

## Injecting a Cydia tweak
1. Download the tweak as a .deb file. To find a website that lets you do this, search Google for something like "Cydia Updates"
* Unpack the .deb file, using the command `dpkg-deb -R file.deb destination`
* Extract and decrypt the app targeted by the Cydia tweak. Save as a .ipa
* Create a new Theos project with the `jailed` template, using the decrypted .ipa
* Copy the unpacked tweak at `destination/Library/MobileSubstrate/DynamicLibraries/tweak-name.dylib` to the root folder of your project, replacing `tweak-name` with the name of the tweak you downloaded
* Add `ADDITIONAL_DYLIBS = tweak-name.dylib` to the top of `Makefile`
* Follow step 9 and 10 of [General usage](#general-usage)

### Changing the install path of the the dylib
You may want to change the install location of `tweak-name.dylib` in the app directory (eg. `Foo.app/MyFrameworks` instead of `Foo.app/Frameworks`). To do this, set the `COPY_PATH` variable to the path you want in your `Makefile`. The default value for this is `Frameworks`. If you add any dependencies, replace every occurrence of `Resources/Frameworks` with `Resources/your-copy-path`.

### Adding dependencies
Many tweaks require external dependencies. To use one, you must first fix the `install name` of the dependency and the libraries it links against.

1. Download and extract the dependency .deb, similar to how you downloaded the tweak
* Follow steps 2 and 3 of [Dynamic frameworks](#dynamic-frameworks)
* Run `install_name_tool -id @rpath/dependency.dylib Resources/Frameworks/dependency.dylib`
* Run `otool -L tweak-name.dylib` to see the current linked path to the dependency
* Run `install_name_tool -change /current/path/to/dependency.dylib @rpath/dependency.dylib tweak-name.dylib`

**Note**: Some dependencies (such as `rocketbootstrap` and `uasharedtools`) do not work with jailed devices, and thus tweaks that require them will not work. If you want to inject a **++** tweak, your best option is using [ppsideloader](https://github.com/eni9889/ppsideloader), which is specifically made for that purpose.

## Using frameworks
External frameworks may be of two types: static and dynamic. To find out which your framework is, run the following command:

    file Foo.framework/Foo | grep -q "Mach-O dynamically linked shared library" && echo "Dynamic" || echo "Static"

### Static frameworks
1. Copy the .framework into your project's root directory
* Open `Makefile` in your favourite text editor
* Add `TWEAK_NAME_LDFLAGS = -F.` and `TWEAK_NAME_CFLAGS = -F.` above `include $(THEOS_MAKE_PATH)/tweak.mk`, replacing `TWEAK_NAME` with the name of your tweak
* Below the lines you just added, add another line: `TWEAK_NAME_FRAMEWORKS = Foo`. Replace Foo with the name of your framework
* If you need to add any libraries, append them to the `LDFLAGS` line. For example, if I wanted to add `libxyz.tbd` to my project, I would change my `LDFLAGS` line to `TWEAK_NAME_LDFLAGS = -F. -lxyz`
* Import your framework in Tweak.xm using `#import <Foo/Foo.h>`

### Dynamic frameworks
1. Dynamic frameworks are only supported in iOS 8 and above. Add `TARGET_IPHONEOS_DEPLOYMENT_VERSION = 8.0` to the beginning of your makefile
* Create a `Resources` folder in your project's root directory. The contents of this directory will be merged with your target app's root directory
* Make a `Frameworks` folder in `Resources`, and copy your framework into that directory
* Follow steps 2 to 6 of [Static frameworks](#static-frameworks), but replace `-F.` with `-FResources/Frameworks` in step 3

### Dylib files
1. Follow steps 2 and 3 of [Dynamic frameworks](#dynamic-frameworks)
* Add `TWEAK_NAME_LDFLAGS = -LResources/Frameworks` above `include $(THEOS_MAKE_PATH)/tweak.mk` in `Makefile`
* Append the library's name to the line you just added. For example, if I wanted to add `libfoo.dylib` to my project, I would add `-lfoo` to the `LDFLAGS` line (note that `lib` gets shortened to `l`)
* Import your framework in Tweak.xm, using `#import "path/to/foo.h"`