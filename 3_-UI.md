- [Activity <-> Layout](#activity-----layout)
  * [Basic](#basic)
    + [`<string>` parameters](#--string---parameters)
  * [ViewBinding](#viewbinding)
    + [Activity](#activity)
    + [Fragment](#fragment)
- [UI components](#ui-components)
  * [Snackbar](#snackbar)
  * [RecycleView for a scrollable list](#recycleview-for-a-scrollable-list)
  * [Top bar Menu](#top-bar-menu)
- [App theme, app icon, polished user experience](#app-theme--app-icon--polished-user-experience)
- [LiveData](#livedata)
- [@BindingAdapter](#-bindingadapter)

# Activity <-> Layout
## Basic
[MainActivity.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/a7d7779603b375126e2906863c18301401479492/u1_KotlinBasics/DiceRoller/app/src/main/java/com/pkon/diceroller/MainActivity.kt)

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        setContentView(R.layout.activity_main)
        
        val rollButton: Button = findViewById(R.id.button)
...

```
[activity_main.xml](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/a7d7779603b375126e2906863c18301401479492/u1_KotlinBasics/DiceRoller/app/src/main/res/layout/activity_main.xml)
  
  
Samples:

```kotlin
lemonImage = findViewById(R.id.image_lemon_state)
lemonImage!!.setOnClickListener {...}
lemonImage!!.setOnLongClickListener {...}
lemonImage!!.setImageResource(imageId)

```

<details>
<summary>Some UI components in a layout file {...}</summary>
Some UI components in a layout file

```xml
    <EditText
        android:id="@+id/cost_of_service"
        android:layout_width="160dp"
        android:layout_height="wrap_content"
        android:hint="@string/cost_of_service"
        android:inputType="numberDecimal"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <RadioGroup
        android:id="@+id/tip_options"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:checkedButton="@id/option_twenty_percent"
        android:orientation="vertical"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/service_question">

        <RadioButton
            android:id="@+id/option_twenty_percent"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/amazing_service" />

        <RadioButton
            android:id="@+id/option_eighteen_percent"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/good_service" />
    </RadioGroup>

```
  
</details>

### `<string>` parameters
```xml
<string name="tip_amount">Tip Amount: %s</string>
```

```kotlin
tipResultView.text = getString(R.string.tip_amount, formattedTip)

```

  
## ViewBinding

```gradle
android {
...
    buildFeatures {
        viewBinding = true
    }
...
}

```

### Activity

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.calculateButton.setOnClickListener { calculateTip()}
        binding.costOfServiceEditText.setOnKeyListener{ view, keyCode, _ -> handleKeyEvent(view, keyCode)}
    }

```

### Fragment
TBD??????????????
  
## DataBinding

[DataBinding code lab](https://developer.android.com/codelabs/android-databinding#2)

# UI components
## Snackbar

```kotlin
    private fun showSnackbar(): Boolean {
        val squeezeText = getString(R.string.squeeze_count, squeezeCount)
        Snackbar.make(
            findViewById(R.id.constraint_Layout),
            squeezeText,
            Snackbar.LENGTH_SHORT
        ).show()
        return true
    }

```

## RecycleView for a scrollable list
Steps:
 - Add recycle view component into layout, [example](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/res/layout/activity_main.xml#L10)
 - Create a layout for a list item, [list_item.xml](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/res/layout/list_item.xml#L8)
- Create a new data class for an item, [Affirmation.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/main/u2_Layouts/MyAffirmations/app/src/main/java/com/example/myaffirmations/data/Affirmation.kt)
- Create an adapter, [AffirmationsAdapter.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/java/com/example/myaffirmations/adapter/AffirmationsAdapter.kt#L12)
- Init recycle view, [MainActivity.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/java/com/example/myaffirmations/MainActivity.kt#L19)
  
Info:  
[[images/recycle_view1.png]]
  
[Training](https://developer.android.com/codelabs/basic-android-kotlin-training-recyclerview-scrollable-list?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fandroid-basics-kotlin-unit-2-pathway-3%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fbasic-android-kotlin-training-recyclerview-scrollable-list#1)
,
[Vertical and Horizontal layouts for item_list.xml](https://github.com/1slash77/01_AndroidBasicsInKotlin/tree/main/u2_Layouts/Dogglers/app/src/main/res/layout)

## Top bar Menu
[Training](https://developer.android.com/codelabs/basic-android-kotlin-training-activities-intents?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fandroid-basics-kotlin-unit-3-pathway-1%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fbasic-android-kotlin-training-activities-intents#7)

<br>
  
# App theme, app icon, polished user experience
[Change the app color theme](https://developer.android.com/codelabs/basic-android-kotlin-training-change-app-theme)
  
[Change the app icon](https://developer.android.com/codelabs/basic-android-kotlin-training-change-app-icon)
  
[Create a more polished user experience](https://developer.android.com/codelabs/basic-android-kotlin-training-polished-user-experience#0)

<br>
  
# LiveData
[Incorporate Lifecycle-Aware Components](https://developer.android.com/codelabs/android-lifecycles#0)

# @BindingAdapter
Binding Adapters are annotated methods used to create custom setters for custom properties of your view.

To do something more complex than simply calling a setter on the Image view, that sets an drawable image. Consider loading images off the UI thread (main thread), from the internet. 


***

1. First, choose a custom attribute to assign the image to an **ImageView**. In the following example it is **imageUrl**.

```kotlin
<ImageView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:imageUrl="@{viewModel.photos.imgSrcUrl}"/>
```

Example of a Binding Adapter:

``` kotlin
@BindingAdapter("imageUrl")
fun bindImage(imgView: ImageView, imgUrl: String?) {
    imgUrl?.let {
        val imgUri = imgUrl.toUri().buildUpon().scheme("https").build()
        imgView.load(imgUri) {
            placeholder(R.drawable.loading_animation)
            error(R.drawable.ic_broken_image)
        }
    }
}

```

The **@BindingAdapter** annotation takes the attribute name as its parameter.

In the **bindImage** method, the first method parameter is the type of the target View and the second is the value being set to the attribute.

***
2. Error status

```kotlin
private fun getMarsPhotos() {
   viewModelScope.launch {
        _status.value = MarsApiStatus.LOADING
        try {
           _photos.value = MarsApi.retrofitService.getPhotos()
           _status.value = MarsApiStatus.DONE
        } catch (e: Exception) {
           _status.value = MarsApiStatus.ERROR
           _photos.value = listOf()
        }
    }
}
```

```kotlin
@BindingAdapter("marsApiStatus")
fun bindStatus(statusImageView: ImageView,
               status: MarsApiStatus?) {
    when (status) {
        MarsApiStatus.LOADING -> {
            statusImageView.visibility = View.VISIBLE
            statusImageView.setImageResource(R.drawable.loading_animation)
        }

        MarsApiStatus.ERROR -> {
            statusImageView.visibility = View.VISIBLE
            statusImageView.setImageResource(R.drawable.ic_connection_error)
        }

        MarsApiStatus.DONE -> {
            statusImageView.visibility = View.GONE
        }
    }
}
```

```xml
<ImageView
   android:id="@+id/status_image"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintLeft_toLeftOf="parent"
    app:layout_constraintRight_toRightOf="parent"
    app:layout_constraintTop_toTopOf="parent"
    app:marsApiStatus="@{viewModel.status}" />
```

***
3. In RecylerView
```kotlin
class AmphibianViewModel : ViewModel() {

...
    private val _amphibians = MutableLiveData<List<Amphibian>>()
    val amphibians: LiveData<List<Amphibian>> = _amphibians
...
}
```

```kotlin
/**
 * Updates the data shown in the [RecyclerView]
 */
@BindingAdapter("listData")
fun bindRecyclerView(recyclerView: RecyclerView, data: List<Amphibian>?) {
    val adapter = recyclerView.adapter as AmphibianListAdapter
    adapter.submitList(data)
}
```

```xml
        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/recycler_view"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="8dp"
            app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            tools:listitem="@layout/list_view_item"
            app:listData = "@{viewModel.amphibians}"
            />
```








