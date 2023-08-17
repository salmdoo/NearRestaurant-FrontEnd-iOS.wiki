### Undefined symbols for architecture arm64: "___llvm_profile_runtime"
**Issue**
```
inker command failed with exit code 1 (use -v to see invocation)

----------------------------------------

LinkDylibError: Failed to build BigCircle.swift

Linking failed: linker command failed with exit code 1 (use -v to see invocation)

ld: warning: directory not found for option '-F/Applications/Xcode.app/Contents/SharedFrameworks-iphonesimulator'
Undefined symbols for architecture arm64:
  "___llvm_profile_runtime", referenced from:
      ___llvm_profile_runtime_user in Pods_NearRestaurant(Pods-NearRestaurant-dummy.o)
     (maybe you meant: ___llvm_profile_runtime_user)
ld: symbol(s) not found for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)
```
**Solution**
To solve this problem, you may want to add `-fprofile-instr-generate` to Build Settings > Linking > Other Linker Flags.

This flag is an option used for coverage output. With this setting in the environment, we succeeded in enabling the preview while enabling the coverage.
> References: [https://stackoverflow.com/questions/58127940/undefined-symbols-llvm-profile-runtime](https://stackoverflow.com/questions/58127940/undefined-symbols-llvm-profile-runtime)

***

### Can't ignore UserInterfaceState.xcuserstate
**Issue**
Using Git for project code management. The "UserInterfaceState.xcuserstate" is explicitly added, but Git it did not ignore it.

**Solution**
* Git is probably already tracking the file.
* Use this, replacing [project] and [username] with your info:
```
git rm --cached [project].xcodeproj/project.xcworkspace/xcuserdata/[username].xcuserdatad/UserInterfaceState.xcuserstate
git commit -m "Removed file that shouldn't be tracked"
```
* Commit the code changed
> References: [https://stackoverflow.com/questions/6564257/cant-ignore-userinterfacestate-xcuserstate](https://stackoverflow.com/questions/6564257/cant-ignore-userinterfacestate-xcuserstate))

***
### Check CocoaPods Dependencies
**Solution**

1. Run pod `deintegrate` in your project's directory to remove all Cocoapods-related configurations.
2. Delete the `Podfile.lock` file.
3. Run `pod install` to install the dependencies again.



