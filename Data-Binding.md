## Data Binding
`build.gradle`

``` xml
    buildFeatures {
        dataBinding true
    }
```

### Activity

#### 1. Simple

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding    

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Use Data Binding to get reference to the views
        binding = DataBindingUtil.setContentView(this, R.layout.activity_main)

        // Initialize data variable in the view
        // It's NOT live data, so you must update it every time
        binding.revenue = revenue
    }
```
  
`activity_main.xml`

```xml
...
    <data>
        <variable
            name="revenue"
            type="Integer" />

        <variable
            name="amountSold"
            type="Integer" />
    </data>

...

        <TextView
            ...
            android:text='@{"$" + revenue.toString()}' // Use revenue value
            ...
            tools:text="$92" />


```
