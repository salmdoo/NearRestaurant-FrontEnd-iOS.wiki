# Undefined symbols for architecture arm64: "___llvm_profile_runtime"
## Issue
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
## Solution
To solve this problem, you may want to add `-fprofile-instr-generate` to Build Settings > Linking > Other Linker Flags.

This flag is an option used for coverage output. With this setting in the environment, we succeeded in enabling the preview while enabling the coverage.
> References: [https://stackoverflow.com/questions/58127940/undefined-symbols-llvm-profile-runtime](https://stackoverflow.com/questions/58127940/undefined-symbols-llvm-profile-runtime)