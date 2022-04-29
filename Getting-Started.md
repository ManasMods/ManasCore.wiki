# Basic Setup

build.gradle
```gradle
//...
repositories {
//...
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
//...
dependencies {
//...
    implementation fg.deobf("curse.maven:manascore-619025:3772895") //3772895 is the file id. Replace this with the file id of the version you want to use
}
```

## Find the file id on CurseForge
Click on the File you want to depend on.

The File is is yellow marked on this pic:

![image](https://user-images.githubusercontent.com/14293974/166008862-67219f3e-0c1e-4d1f-acfd-ba6074601ae0.png)

