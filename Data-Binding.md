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
    }
```