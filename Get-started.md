# Get started
[![Maven Central](https://img.shields.io/maven-central/v/io.github.Rosemoe.CodeEditor/editor.svg?label=Maven%20Central)]((https://search.maven.org/search?q=io.github.Rosemoe.CodeEditor%20editor))
## Add denpendency
### Use Gradle
Add dependencies to your app directly.   
Now the project is available in Maven Central, you do not have to extra repos to your gradle file.
You will need to add severals lines to your **app's** `build.gradle` like this:
```Gradle (Recommended)
implementation 'com.github.Rosemoe.CodeEditor:<moduleName>:<versionName>'
```
Available modules:     
* editor
* language-base
* language-java
* language-universal
* language-html
* language-python    
### Use sources directly
To include this project into your project:  
* Copy `editor` module into your project and add it to your module's dependency.   
* Copy `language-base` if you want to use languages we have created. Otherwise, you have done the process.   
* Copy `language-java` , `language-universal`, `language-python`, `language-html` into your project if required.   