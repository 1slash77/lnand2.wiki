[Training](https://developer.android.com/codelabs/kotlin-coroutines?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fandroid-coroutines%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fkotlin-coroutines#0)

```kotlin
dependencies {
  ...
  implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.6.4"
  implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.6.4"
}

```
As on 23-Oct-2022, the latest release is 1.6.4  
Check the latest [Kotlin Coroutines releases page](https://github.com/Kotlin/kotlinx.coroutines/releases).
  
Scopes:
* GlobalScope - within an app lifecycle
* lifecycleScope - within an activity lifecycle
* viewModelScope - within ViewModel lifecycle

