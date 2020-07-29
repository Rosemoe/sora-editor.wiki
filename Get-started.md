## Get started
### Use Gradle
* Step 1.Add the JitPack repository to your build file
Add it in your root build.gradle at the end of repositories:
```Gradle
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
 ```
* Step 2. Add the dependency to your app
Remember to replace 'versionName' to the correct version name.   
```Gradle
dependencies {
  implementation 'com.github.Rosemoe.CodeEditor:editor:versionName'
}
```
Available modules:     
editor,language-base,language-java,language-universal,language-s5d    
### Use source directly
To include this project into your project:  
* Copy `editor` module into your project and add it to your module's dependency.   
* Copy `language-base` if you want to use languages we have created. Otherwise, you have done the process.   
* Copy `language-java` , `language-s5d` , `language-universal` into your project if required.   