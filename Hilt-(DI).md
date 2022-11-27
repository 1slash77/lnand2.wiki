[Lesson](https://developer.android.com/codelabs/android-hilt?hl=en#2)
  
[Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
  
[Component scopes](https://developer.android.com/training/dependency-injection/hilt-android#component-scopes)
  
[Component hierarchy](https://developer.android.com/training/dependency-injection/hilt-android#component-hierarchy)
  
@HiltAndroidApp - annotation for marking the Application class where the Dagger components should be generated.
  
@AndroidEntryPoint - marks an Android component class to be setup for injection with the standard Hilt Dagger Android components.
  
@Inject - identifies injectable constructors, methods, and fields.
  
@Module - annotates a Hilt module for non-constructor dependencies.
  
@InstallIn(SingletonComponent::class) - which container the annotated class should be add in.

@Singleton - identifies a type that the injector only instantiates once.
  
@Provides - annotates methods of a module to create a provider method binding.
  
@Binds - annotates abstract methods of a @Module that delegate bindings.
  
@Qualifier - annotates a new qualifier (to have two implementations of interface)
  
@EntryPoint - annotation for marking an interface as an entry point into a generated component.


  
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
To add a container **that is attached to the app's lifecycle**, we need to annotate the `Application` class with `@HiltAndroidApp`

```kotlin
@HiltAndroidApp
class LogApplication : Application() {
    ...
}

```
**`@HiltAndroidApp`** triggers Hilt's code generation, including a base class for your application that can use dependency injection. The application container is the parent container for the app, which means that other containers can access the dependencies that it provides.



### Filed injection
Marks an Android component class to be setup for injection with the standard Hilt Dagger Android components.
  
Annotating Android component class with **`@AndroidEntryPoint`** creates a dependencies container that follows the Android class lifecycle:
```kotlin
@AndroidEntryPoint
class LogsFragment : Fragment() {
    //Warning: Fields injected by Hilt cannot be private.    
    @Inject lateinit var logger: LoggerLocalDataSource
    @Inject lateinit var dateFormatter: DateFormatter
      
...
}

```
Also, an `Activity` that hosts this `Fragment` must be annotated too:

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() { ... }

```

### Tell Hilt how to provide a dependency
Add **`@Inject`** before a constructor of a class
```kotlin
@Singleton
class LoggerLocalDataSource @Inject constructor(private val logDao: LogDao) {
    ...
}

```
**`@Singleton`** scopes an instance of the class to the `application container`.
 
   
### Hilt module (@Provides)
A module tells Hilt how to provide instances of different types (when a constructor is not accessible/applicable)
  
**`@Module`** - a keyword to define a Hilt module.
  
**`@InstallIn`** tells Hilt the containers where the bindings are available by specifying a Hilt component.
  
**`@Provides`** tell Hilt this function provides an instance of ..returned type

```kotlin
@InstallIn(SingletonComponent::class)
@Module
object DatabaseModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext appContext: Context): AppDatabase {
        return Room.databaseBuilder(
            appContext,
            AppDatabase::class.java,
            "logging.db"
        ).build()
    }

    @Provides
    fun provideLogDao(database: AppDatabase): LogDao {
        return database.logDao()
    }
}

```
 
   
### Hilt module (@Binds)
To tell Hilt what implementation to use for **an interface**, you can use the **`@Binds`** annotation on a function inside a Hilt module.
  
`@InstallIn(ActivityComponent::class)` - install to Activity container.
  
`AppNavigatorImpl` - a class name of the interface implementation.

```kotlin
@InstallIn(ActivityComponent::class)
@Module
abstract class NavigationModule {

    @Binds
    abstract fun bindNavigator(impl: AppNavigatorImpl): AppNavigator
}
```
  
and add **`@Inject`** into an implementation class:
  
```kotlin

class AppNavigatorImpl @Inject constructor(
    private val activity: FragmentActivity
) : AppNavigator {
    ...
}

```
  
  
### Two implementations for the same interface
We should use qualifiers:

```kotlin
@Qualifier
annotation class InMemoryLogger

@Qualifier
annotation class DatabaseLogger

``` 
and mark each implementation by a particular qualifier:

```kotlin
@InstallIn(SingletonComponent::class)
@Module
abstract class LoggingDatabaseModule {

    @DatabaseLogger
    @Singleton
    @Binds
    abstract fun bindDatabaseLogger(impl: LoggerLocalDataSource): LoggerDataSource
}

@InstallIn(ActivityComponent::class)
@Module
abstract class LoggingInMemoryModule {

    @InMemoryLogger
    @ActivityScoped
    @Binds
    abstract fun bindInMemoryLogger(impl: LoggerInMemoryDataSource): LoggerDataSource
}

```
and when injecting we should set which implementation use:

```kotlin
@AndroidEntryPoint
class LogsFragment : Fragment() {

    @InMemoryLogger
    @Inject lateinit var logger: LoggerDataSource
    ...
}

```
  
### Inject dependencies in classes not supported by Hilt
**`@EntryPoint`** - is the boundary place where you can get Hilt-provided objects from code that cannot use Hilt to inject its dependencies. It is the point where code first enters into containers managed by Hilt.
  
- Add an interface with **`@EntryPoint`** annotation;
- Add a function that uses Hilt Entry Point interface;

```kotlin
class LogsContentProvider: ContentProvider() {

    @InstallIn(SingletonComponent::class)
    @EntryPoint
    interface LogsContentProviderEntryPoint {
        fun logDao(): LogDao
    }

    private fun getLogDao(appContext: Context): LogDao {
        val hiltEntryPoint = EntryPointAccessors.fromApplication(
            appContext,
            LogsContentProviderEntryPoint::class.java
        )
        return hiltEntryPoint.logDao()
    }

// getLogDao() can be used within this class.

```

