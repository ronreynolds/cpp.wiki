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
