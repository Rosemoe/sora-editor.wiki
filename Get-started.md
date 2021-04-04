## Get started
[![](https://jitpack.io/v/Rosemoe/CodeEditor.svg)](https://jitpack.io/#Rosemoe/CodeEditor) 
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
```Gradle
dependencies {
  implementation 'com.github.Rosemoe.CodeEditor:<moduleName>:<versionName>'
}
```
Available modules:     
* editor
* language-base
* language-java
* language-universal
* language-s5d
* language-html
* language-python    
### Use sources directly
To include this project into your project:  
* Copy `editor` module into your project and add it to your module's dependency.   
* Copy `language-base` if you want to use languages we have created. Otherwise, you have done the process.   
* Copy `language-java` , `language-s5d` , `language-universal`, `language-python`, `language-html` into your project if required.   