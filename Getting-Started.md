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

