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
  * get `gcc`
    * even tho i work on a Windows system (mostly) i would prefer to not use a M$ compiler (even if it is free, which it wasn't long ago).
    * also if i build with `gcc` then this same project should build fine on my Linux system. :)
