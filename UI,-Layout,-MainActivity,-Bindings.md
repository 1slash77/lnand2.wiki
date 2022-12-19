- [Basic](#basic)
  * [Samples:](#samples-)
    + [Snackbar](#snackbar)
    + [Some UI components in a layout file](#some-ui-components-in-a-layout-file)
    + [`<string>` parameters](#string-parameters)
- [ViewBinding](#viewbinding)
    + [Activity](#activity)
    + [Fragment](#fragment)

# Basic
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
  
  
## Samples:

```kotlin
lemonImage = findViewById(R.id.image_lemon_state)
lemonImage!!.setOnClickListener {...}
lemonImage!!.setOnLongClickListener {...}
lemonImage!!.setImageResource(imageId)

```

### Snackbar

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

### Some UI components in a layout file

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
  
### `<string>` parameters
```xml
<string name="tip_amount">Tip Amount: %s</string>
```

```kotlin
tipResultView.text = getString(R.string.tip_amount, formattedTip)

```

  
# ViewBinding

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

# App theme, app icon, polished user experience
[Change the app color theme](https://developer.android.com/codelabs/basic-android-kotlin-training-change-app-theme)
  
[Change the app icon](https://developer.android.com/codelabs/basic-android-kotlin-training-change-app-icon)
  
[Create a more polished user experience](https://developer.android.com/codelabs/basic-android-kotlin-training-polished-user-experience#0)
  
# RecycleView for a scrollable list

[[images/recycle_view1.png]]
  
**Design** view, drag a RecyclerView into the layout.

```xml
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scrollbars="vertical"
        app:layoutManager="LinearLayoutManager" /> // Also, you can change layoutManager from an activity/fragment

```
  
Create a layout for items, **File > New > Layout Resource File**
[[images/recycle_view2.png]]


```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/item_title"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />

```




