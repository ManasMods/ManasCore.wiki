# Basic Setup with CurseMaven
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

The file id is is yellow marked on this pic:

![image](https://user-images.githubusercontent.com/14293974/166008862-67219f3e-0c1e-4d1f-acfd-ba6074601ae0.png)

# Basic Setup with a local dependency
1. Download the ManasCore jar from CurseForge (or any other trusted source)
2. Create a new directory called `libs` in the root path of your project
3. Place the downloaded jar file into the `libs` directory

Your file structure should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166137166-44dec1ec-46b4-4f64-8c99-3b4bf58dde97.png)

Now add the following lines to your `build.gradle` file:

```gradle
//...
repositories {
//...
    flatDir {
        dir 'libs'
    }
}
//...
dependencies {
//...
    implementation fg.deobf("com.github.manasmods:manascore:${minecraftVersion}-<manas_core_version>") //replace <manas_core_version> with a version number (like 0.0.0.5)
}
```

