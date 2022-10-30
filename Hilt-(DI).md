[Lesson](https://developer.android.com/codelabs/android-hilt?hl=en#2)
  
[Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
  
[Component scopes](https://developer.android.com/training/dependency-injection/hilt-android#component-scopes)
  
[Component hierarchy](https://developer.android.com/training/dependency-injection/hilt-android#component-hierarchy)
  
  
<details>
<summary>Dependencies {...}</summary>

```kotlin
// Project build.gradle
buildscript {
    ...
    ext.hilt_version = '2.40'
    dependencies {
        ...
        classpath "com.google.dagger:hilt-android-gradle-plugin:$hilt_version"
    }
}

// Module build.gradle
plugins {
    ...
    id 'kotlin-kapt'
    id 'dagger.hilt.android.plugin'
}
...
dependencies {
    ...
    implementation "com.google.dagger:hilt-android:$hilt_version"
    kapt "com.google.dagger:hilt-android-compiler:$hilt_version"
}

```
</details>  
  
  
### Hilt in your Application class

```kotlin
@HiltAndroidApp
class LogApplication : Application() {
    ...
}

```

### Filed injection

```kotlin
@AndroidEntryPoint
class LogsFragment : Fragment() {
    //Warning: Fields injected by Hilt cannot be private.    
    @Inject lateinit var logger: LoggerLocalDataSource
    @Inject lateinit var dateFormatter: DateFormatter
      
...
}

```

### How to annotate instance

```kotlin
class LoggerLocalDataSource @Inject constructor(private val logDao: LogDao) {
    ...
}

```
