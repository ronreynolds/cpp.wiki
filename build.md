since Gradle is an excellent build environment for Java (and i have all the aliases set up) it made sense to build my C++ with Gradle as well.  just need to find a compiler. :)

* https://docs.gradle.org/current/userguide/building_cpp_projects.html
  * get plugin
```
plugins {
    `cpp-application` // or `cpp-library`
}
version = "1.2.1"
```
  * declare dependencies
```
application {
    dependencies {
        implementation(project(":common"))
    }
}
```
  * get a compiler
    * [Visual Studio Community version](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSFeaturesPage&passive=true&tailored=cplus&cid=2031#cplusplus)
      * for now i'll use this one but i would prefer not to if possible (TBD)
    * `gcc`
      * even tho i work on a Windows system (mostly) i would prefer to not use a M$ compiler (even if it is free, which it wasn't long ago).
      * also if i build with `gcc` then this same project should build fine on my Linux system. :)
        * actually since i'm using Gradle to build it'll find whatever compiler is available so the project should work fine on my Linux box so long as `gcc` is installed.
  * get an IDE
    * been using IntelliJ IDE for 8+ years; will see if that works well enough for C++; i know it's the best tool for Java but i'm not sure how it'll hold up against M$ Visual Studio. :-/ (which, btw, is 4.56GB massive!!  not sure if it's possible to get just the compiler without the UI; i can't imagine just the compiler being so freakishly huge) 

# Actual Steps Taken
* download [Cygwin for Windows](https://cygwin.com/install.html)
  * download [Gpg4win](https://gnupg.org/download/) to verify Cygwin `setup.exe`
    * create my own GPG signature so i can certify the cygwin signatured so i can verify the Cygwin `setup.exe`
    * not as bad as i expected and now i should be able to sign my own libraries for upload into Maven Central (separate project)
      * TODO - create revocation certificate so i can revote my public certificate just in case things go very sideways
* install Cygwin with gcc-c++ library
  * install SDKMan because that's how [Gradle is installed in Cygwin](https://docs.gradle.org/current/userguide/installation.html)
  * install `unzip` and `zip` to support `curl -s "https://get.sdkman.io" | bash` (an install technique i LOATHE because it's so stupidly trusting)
  * install Gradle into Cygwin via SDKMan (`sdk install gradle`)
    * FAIL
```
curl: Failed to open /home/tequi/.sdkman/tmp/gradle-9.1.0.headers.tmp
curl: (23) Failed writing received data to disk/application
grep: /home/tequi/.sdkman/tmp/gradle-9.1.0.headers.tmp: No such file or directory
mv: cannot stat '/home/tequi/.sdkman/tmp/gradle-9.1.0.bin': No such file or directory
```
    * thinking...
* found the above was not needed since i already have Gradle installed and verified that Cygwin can execute `/cygdrive/c/bin/gradle-8.7/bin/gradle`; looks like a job for an alias. :)
* had to change `gradlew` interpreter comment from `#!/bin/sh` to `#!/bin/bash` (for whatever reason `sh` on Cygwin doesn't even like blank lines in the script file; possibly it's not the `sh` expected by default?)
* btw, the fix for the `vi` error "E1187: Failed to source defaults.vim" is `touch ~/.exrc` because of complexities described [here](https://stackoverflow.com/questions/70838574/)

and now i have C++ compile errors to work with when i run the gradle build!  (yay errors!) (ROFL)

