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
Steps:
 - Add recycle view component into layout, [example](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/res/layout/activity_main.xml#L10)
 - Create a layout for a list item, [list_item.xml](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/res/layout/list_item.xml#L8)
- Create a new data class for an item, [Affirmation.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/main/u2_Layouts/MyAffirmations/app/src/main/java/com/example/myaffirmations/data/Affirmation.kt)
- Create an adapter, [AffirmationsAdapter.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/java/com/example/myaffirmations/adapter/AffirmationsAdapter.kt#L12)
- Init recycle view, [MainActivity.kt](https://github.com/1slash77/01_AndroidBasicsInKotlin/blob/ede9a767f427438554cc06c312eb78a503544306/u2_Layouts/MyAffirmations/app/src/main/java/com/example/myaffirmations/MainActivity.kt#L19)
  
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
  <br>
Create a layout for items, **File > New > Layout Resource File**
[[images/recycle_view2.png]]
  
`list_item.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>

<!--
You can use MateriaCardView as a wrapper for a layout
Move "http://schemas.android.com/apk/res/android" from LinearLayout to top level
-->
<com.google.android.material.card.MaterialCardView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp">

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp"
    >

    <ImageView
        android:id="@+id/image_item"
        android:layout_width="match_parent"
        android:layout_height="194dp"
        android:importantForAccessibility="no"
        android:scaleType="centerCrop" />

    <TextView
        android:id="@+id/item_title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textAppearance="?attr/textAppearanceHeadline6"
        />
</LinearLayout>
</com.google.android.material.card.MaterialCardView>

```




