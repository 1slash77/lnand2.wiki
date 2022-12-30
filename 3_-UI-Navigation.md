# Intent
### Explicit Intent:

```kotlin
            val intent = Intent(context, DetailActivity::class.java)
            intent.putExtra(LETTER, holder.button.text.toString())
            context.startActivity(intent)
```
[source](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/9aa26ae52b185b7e6fd0f70b3d5c2f390fca2792/u3_Navigation/Words-app-starter/app/src/main/java/com/example/wordsapp/LetterAdapter.kt#L69)
<br>  
  
### Get data:

``` kotlin
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Retrieve the LETTER from the Intent extras
        // intent.extras.getString returns String? (String or null)
        // so toString() guarantees that the value will be a String
        val letterId = intent?.extras?.getString(LETTER).toString()
    }

```
  
  
### Implicit Intent:
  
```kotlin
    const val SEARCH_PREFIX = "https://www.google.com/search?q="

    val queryUrl: Uri = Uri.parse("${DetailActivity.SEARCH_PREFIX}${item}")
    val intent = Intent(Intent.ACTION_VIEW, queryUrl)
    context.startActivity(intent)

```
[source](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/9aa26ae52b185b7e6fd0f70b3d5c2f390fca2792/u3_Navigation/Words-app-starter/app/src/main/java/com/example/wordsapp/WordAdapter.kt#L88)
  
<br>

# Lifecycle
## Activity
[The activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
  
[[images/activity_lifecycle.png]]
