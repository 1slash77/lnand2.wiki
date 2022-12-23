- [Convert Int to binary string](#convert-int-to-binary-string)
- [with()](#with--)
- [While, for, loop, foreach, n in names](#while--for--loop--foreach--n-in-names)
- [vararg](#vararg)
- [Formating](#formating)
***
  

### Convert Int to binary string
```kotlin
fun Int.to32bitString(): String =
    this.toUInt().toString(radix=2).padStart(Int.SIZE_BITS, '0')

fun Byte.to8bitString(): String =
    this.toUByte().toString(radix=2).padStart(Byte.SIZE_BITS, '0').padStart(Int.SIZE_BITS, '-')
```
  
### with()

```kotlin
class A(val p1: Int, val p2:String)

val a = A()
with(a) {
    println(p1)
    println(p2)
}

```
  
### While, for, loop, foreach, n in names

```kotlin
val names = listOf("Jessica", "Henry", "Alicia", "Jose")
for (name in names) {
    println("$name - Number of characters: ${name.length}")
}

for (item: Int in ints) {...}

for (i in 1..3) {
    println(i)
}

for (i in 6 downTo 0 step 2) {
    println(i)
}

for (i in array.indices) {
    println(array[i])
}

for ((index, value) in array.withIndex()) {
    println("the element at $index is $value")
}

while (x > 0) {
    x--
}

do {
    val y = retrieveData()
} while (y != null) // y is visible here!


```

### vararg

```kotlin
fun foo(vararg val toppings: String) {
    val s = toppings.joinToString()

}

```


### Formating

```kotlin
val formattedTip = NumberFormat.getCurrencyInstance().format(tip)

```

### Annotations

```kotlin
data class Affirmation(
   @StringRes val stringResourceId: Int,
   @DrawableRes val imageResourceId: Int
)
// These annotations will help to avoid accidentally swap parameters, because both params are Int 

```

### LayoutInflater

```kotlin
//Sample #1
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
    }
}

// Sample #2
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ItemViewHolder {
        val view: View = LayoutInflater.from(parent.context).inflate(R.layout.list_item, parent, false)
        return ItemViewHolder(view)
    }
```

### Collections, Lists, Arrays

```kotlin
println(peopleAges.map { "${it.key} is ${it.value}" }.joinToString(", ") )

val filteredNames = peopleAges.filter { it.key.length < 4 }
println(filteredNames)



```
